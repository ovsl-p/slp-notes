---
title: buckpal で読むヘキサゴナルアーキテクチャ
aliases: [buckpal で読むヘキサゴナルアーキテクチャ, buckpal, ヘキサゴナルアーキテクチャ, ヘキサゴナル, ポートとアダプター, ポート・アダプター, hexagonal architecture]
domain: programming
tags: [architecture, hexagonal, ports-and-adapters, dependency-inversion, java, spring-boot, jpa, archunit]
created: 2026-12-26
updated: 2026-12-26
status: growing
prerequisites: [オブジェクト指向, 依存性逆転の原則, Spring Boot の DI, JPA, ArchUnit]
related: []
sources:
  - https://github.com/thombergs/buckpal
  - https://reflectoring.io/spring-hexagonal/
---

# buckpal で読むヘキサゴナルアーキテクチャ

## ひとことで

Spring Boot の送金アプリ1本で、ヘキサゴナルアーキテクチャの層・ポート・依存の向きを実装したサンプル。ドメインは外側のパッケージを import しない。

## 使いどころ

- ヘキサゴナル、オニオン、クリーンアーキテクチャの用語(ポート、アダプタ、依存性逆転)をコードで確かめたいとき
- 自分のリポジトリで層の分け方を見直すときの見本がほしいとき
- 依存の向きをテストで機械的に守る書き方(ArchUnit)を知りたいとき

## 前提となる知識

| 用語 | 一言の説明 |
| --- | --- |
| ヘキサゴナルアーキテクチャ | 業務の中心を interface の境界で囲み、HTTP や DB へのアクセスを境界の実装として外から差し込む形。ポートとアダプターとも呼ぶ |
| 依存性逆転の原則 | 内側の層が interface を定義し、外側の層がそれを実装する。呼び出しは外から内へ流れるのに、ソース上の依存は内から外を見ない |
| Spring Boot の DI | `@Component` を付けたクラスを起動時に作り、interface の実装をコンストラクタへ注入する |
| JPA エンティティ | テーブルの1行に対応するクラス。ドメインモデルとは別に定義できる |
| ArchUnit | クラスの依存関係を JUnit のテストとして検査するライブラリ |

## 本体の解説

### 層の分け方

`io.reflectoring.buckpal` の下は、層の名前がそのままパッケージになっている。入口アダプタが HTTP を受け、入口ポートの interface を呼び、ユースケースがドメインと出口ポートを使い、出口ポートの実装が JPA で DB を触る。

![[assets/programming/buckpal-layers.svg]]

| 層 | パッケージ | ファイル | 行数 | 役割 |
| --- | --- | ---: | ---: | --- |
| 入口アダプタ | `adapter.in.web` | 1 | 27 | HTTP のパス変数を値オブジェクトに詰め替え、ユースケースを呼ぶ |
| 入口ポート | `application.port.in` | 5 | 44 | 外から呼べる操作の interface |
| ユースケース | `application.domain.service` | 4 | 90 | 1リクエストぶんの手順。トランザクション境界 |
| ドメイン | `application.domain.model` | 4 | 198 | 残高と入出金の規則。フレームワークを参照しない |
| 出口ポート | `application.port.out` | 3 | 34 | ユースケースが外に求める操作の interface |
| 出口アダプタ | `adapter.out.persistence` | 7 | 200 | 出口ポートを JPA で実装する |

Java の import を機械的にたどると、層をまたぐ参照は次のとおり。

| 参照元 → 参照先 | 件数 |
| --- | ---: |
| adapters.in → ports | 2 |
| adapters.in → domain | 2 |
| application → ports | 7 |
| application → domain | 4 |
| ports → domain | 9 |
| adapters.out → ports | 3 |
| adapters.out → domain | 7 |

内側から外側(adapter)へ向かう参照は0件で、`application.domain.model` が import しているのは `java.time`、`java.util`、`java.math`、lombok だけ。ドメインが DB や Web の都合から離れているのは、この一方向の依存が保たれているからで、`Account` は JPA エンティティを経由せずに `AccountMapper` が組み立てる。

### 依存ルールをテストで守る

`DependencyRuleTests.java` が ArchUnit で同じ規則を検査する。`HexagonalArchitecture` ビルダーに `withDomainLayer("application.domain")`、`withAdaptersLayer("adapter")`、`withApplicationLayer("application")` を宣言し、全クラスを走査して違反があればテストを落とす。`domainModelDoesNotDependOnOutside`(33行目)は、ドメインモデルが `java..` と `lombok..` 以外に依存していないことを見る。

`common/` の `@UseCase`、`@WebAdapter`、`@PersistenceAdapter` は `@Component` を包んだ自作アノテーション。Spring の DI に載せつつ、クラス宣言の側で層の名乗りを見せる役目がある。

### 送金リクエストの流れ

![[assets/programming/buckpal-flow.svg]]

`SendMoneyService.sendMoney()` は `SendMoneyService.java:27` から始まる。

1. `SendMoneyController` がパス変数を受け取り、`new SendMoneyCommand(...)` を作る。レコードのコンストラクタで `validate(this)` が走り、`@NotNull` と `@PositiveMoney` を検査する。金額が0以下ならここで 400 が返る。
2. コントローラは `sendMoneyUseCase.sendMoney(command)` を呼ぶ。依存しているのは interface の `SendMoneyUseCase` で、`SendMoneyService` ではない。
3. `SendMoneyService` は上限額を超えていないか確認し(超えれば `ThresholdExceededException`)、`loadAccountPort.loadAccount()` で送金元と送金先を読み込む。基準日は「10日前」で、`Account` は基準日の残高と直近の入出金だけを持つ。
4. `sourceAccount.withdraw(money, targetAccountId)` が残高を確かめ、足りなければ false を返して終わる。足りれば `Account` の中に負の `Activity` が増える。続けて `targetAccount.deposit(...)` を呼ぶ。
5. `updateAccountStatePort.updateActivities(account)` を2回呼ぶ。`AccountPersistenceAdapter` は ID の付いていない新しい `Activity` だけを JPA エンティティに変換して保存する(`AccountPersistenceAdapter.java:60`)。
6. `@Transactional` は `SendMoneyService` のクラスに付いている。`AccountLock` の実装は `NoOpAccountLock` で、ロックは何もしない。

## 具体例・コード

テストは層の内側から外側へ積み上がっている。読む順番と対応するテストを並べる。

| 読む場所 | 分かること | 対応するテスト |
| --- | --- | --- |
| `README.md`、`SendMoneyUseCase.java` | このアプリが何をするか | `SendMoneySystemTest` |
| `SendMoneyController.java`、`SendMoneyCommand.java` | 入口の型と検証 | `SendMoneyControllerTest` |
| `SendMoneyService.java` | 1リクエストの手順 | `SendMoneyServiceTest` |
| `Account.java`、`ActivityWindow.java`、`Money.java` | 残高の規則 | `AccountTest`、`ActivityWindowTest` |
| `port/out/*.java`、`AccountPersistenceAdapter.java` | 境界と実装の対応 | `AccountPersistenceAdapterTest` |
| `AccountMapper.java`、`NoOpAccountLock.java` | JPA との変換、差し替え可能な実装 | 同上 |
| `DependencyRuleTests.java`、`archunit/` | 依存ルールの書き方 | それ自身 |

`SendMoneyServiceTest` は出口ポートをモックにしているので、DB も Spring も起動せずにユースケースだけを試せる。`AccountPersistenceAdapterTest` は `@DataJpaTest` と SQL フィクスチャで、実物の DB に近い形で出口アダプタを見る。

## つまずきポイント

- 「`domain/service` はドメイン層」は間違い。`SendMoneyService` は port を import するユースケース層で、外を参照しないのは `domain/model` だけ。
- 「`@UseCase` は Spring の `@Service`」は間違い。中身は `@Component` で、ステレオタイプの名前が違うだけ。
- 「`loadAccount` の第2引数はログの開始日」は間違い。この日より前の入出金を計算して残高を基準値にまとめる基準日。
- 「`AccountLock` は DB の排他ロック」は間違い。実装の `NoOpAccountLock` は何もしない。
- 「`AccountPersistenceAdapter` は外から呼べる」は間違い。package-private で、同じパッケージのテストからしか触れない。

## 関連ノート

設計パターンを扱ったノートはまだ無い。

## 出典

- リポジトリ: https://github.com/thombergs/buckpal (commit dc819c6, 2023-07-24)
- README.md: 書籍『Get Your Hands Dirty on Clean Architecture』第2版の付属コード
- build.gradle: Spring Boot 3.1.0、ArchUnit 1.0.1、Java 17
- 記事: https://reflectoring.io/spring-hexagonal/
- 数値は `analyze_repo.py` で計測(空行とコメント行を除く main 31ファイル 688行、test 17ファイル 812行、import 46本)
