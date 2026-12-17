---
title: IAM と権限の仕組み
aliases: [IAM と権限の仕組み, IAM, ポリシー評価, AssumeRole, 権限の境界, セッションポリシー, IAM ロール, RCP]
domain: web
tags: [aws, iam, security, policy, sts, federation]
created: 2026-11-15
updated: 2026-12-17
status: growing
prerequisites: [認証と認可の違い, JSON の読み方, 一時認証情報という考え方]
related: ["[[マルチアカウントのガバナンス]]", "[[VPC とネットワークの基礎]]", "[[つなぎ方の選択]]", "[[暗号化と秘密情報の管理]]"]
sources:
  - https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.md
  - https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.md
  - https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.md
  - https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.md
  - https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.md
  - https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.md
  - https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.md
  - https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.md
  - https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_authorization_policies.md
  - https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_terms-and-concepts.md
---

# IAM と権限の仕組み

## ひとことで

誰が・何を・どのリソースにできるかをポリシーで書き、明示的な拒否が最優先で、書き忘れは全部拒否になる。

## 使いどころ

403 が出たとき、S3 が読めないとき、別アカウントから届かないとき、原因は評価の順番のどこかにあることが多い。SCP や RCP も、この評価の中で働く層のひとつになる。

順番を知っていれば、どの層で止まっているかを切り分けられ、足す場所を間違えない。権限を足すより「なぜ足りないのか」を説明できるほうが、実務では強い。

## 前提となる知識

| 用語 | 一言の説明 |
|---|---|
| 認証と認可 | 「誰か」を決めるのが認証、「何をしてよいか」が認可。IAM は後者。 |
| プリンシパル | 操作する側。ユーザー、ロール、AWS のサービス。 |
| JSON | ポリシーは JSON。Effect、Action、Resource の3つが骨格。 |
| 一時認証情報 | 期限つきの鍵。ロールを使うとこれが手に入る。 |

## 本体の解説

![[assets/web/aws-iam-evaluation.svg]]

### 1. 3つの登場人物

操作する側をプリンシパル、操作される側をリソース、その間を決めるのがポリシーだ。

ポリシーは2種類ある。プリンシパルに貼るものをアイデンティティベース、リソースに貼るものをリソースベースと呼ぶ。S3 のバケットポリシーや KMS のキーポリシーが後者にあたる。

リソースベースのポリシーだけが `Principal` を書ける。誰に許すかをリソース側から指定できるのは、こちらだけだ。

### 2. 評価の順番

判定は次の順になる。

1. どこかに明示的な拒否（`Deny`）があれば、その時点で拒否
2. 上限（SCP、RCP、権限の境界、セッションポリシー）のすべての中で許可されていて、かつアイデンティティかリソースのポリシーで許可されていれば許可。同じアカウント内なら片方で足り、別アカウントは §5 の両側ルールになる
3. どれかで許可が無ければ拒否（暗黙の拒否）

許可は足し算で決まり、上限はすべてを満たした範囲だけが残る。上限の中に Allow が無ければ、アイデンティティ側で許可していても止まる。

止まり方は上限の種類で変わる。SCP は、既定の FullAWSAccess に `Deny` を足す拒否リスト型で運用することが多く、その場合は明示的な拒否で止まる。許可リスト型にすれば暗黙の拒否になる。権限の境界とセッションポリシーは、Allow が無ければ暗黙の拒否で止まる。

だから「許可を足したのに通らない」ときは、明示的な拒否を先に探し、次に上限のどこで許可されていないかを見る。組織の SCP、バケットポリシーの拒否、KMS のキーポリシー、境界のどれかが止めている。

### 3. ロールと AssumeRole

ロールは「権限の束」で、人にもサービスにも、別アカウントにも貸せる。

引き受けるときは STS の `AssumeRole` を呼ぶ。返ってくるのは期限つきの一時認証情報で、IAM ユーザーのアクセスキーのような長期の鍵ではない。

ロールには信頼ポリシーがある。「誰がこのロールを引き受けられるか」を書く場所で、権限を書くポリシーとは別物になる。ここを間違えると、権限は足りているのに AssumeRole が拒否される。

人の代わりに動く処理（CI、Lambda、EC2）は、原則ロールにする。鍵を配らずに済むのが最大の利点だ。

#### ロールの連鎖で有効期限が1時間に縮む

ロールの連鎖（role chaining）は、あるロールの一時認証情報で別のロールを引き受けることだ。コンソールのロール切り替え、CLI、API のいずれでも起きる。連鎖したセッションの最大は1時間で、ロールに設定した最大セッション時間（最長12時間）より優先する。`DurationSeconds` に1時間を超える値を渡すと、AssumeRole は失敗する。

IAM ユーザーの長期認証情報から最初のロールを引き受けるだけなら連鎖ではない。セッションタグを transitive にすると、連鎖先のセッションへタグが渡る。

### 4. 上限をかける4つ

許可を絞る道具は、貼る場所が違う。

| 道具 | 何を縛るか | 誰が設定するか |
|---|---|---|
| SCP | アカウント内のプリンシパルの操作 | 組織の管理者 |
| RCP | アカウント内のリソースへの操作 | 組織の管理者 |
| 権限の境界 | 1つのユーザーやロールの最大権限 | アカウントの管理者 |
| セッションポリシー | 引き受けたセッションの最大権限 | 引き受ける側 |

SCP、RCP、権限の境界、セッションポリシーはどれも、許可はせず上限を下げるだけで共通している。

境界がどこまで掛かるかは、リソースベースのポリシーが誰に許可したかで変わる。同じアカウント内で IAM ユーザーやロールセッションの ARN に直接許可した場合は、境界で止まらない。IAM ロールの ARN に許可した場合は、境界の暗黙の拒否で止まる。クロスアカウントのアクセスは呼び出し元の評価になるので、境界はそちら側にかかる。

SCP が組織の外からのリソースベースの許可を止められないのは、SCP が掛かるのがそのアカウントのプリンシパルだけだからである。リソース側から上限をかけるのが RCP（resource control policy）で、そのアカウントのリソースへの操作に、呼び出し元がどこにいても上限をかける。同じアカウントのプリンシパルからの操作にも掛かるが、管理アカウントのリソース、サービスリンクロール、AWS マネージドの KMS キーは対象外になる。かかるのは、S3、STS、KMS、SQS、Secrets Manager など対応しているサービスだけになる。

#### 同じアカウント内で、境界とリソースベースの許可が競合する例

同じアカウントでも、バケットポリシーの Principal（許可の対象を指定する欄）をロールの ARN にするか、ロールセッションの ARN にするかで、権限の境界の暗黙の拒否が掛かるかどうかが変わる。

セットアップは次のとおり。アカウント 123456789012 のロール app-role に、ec2:* だけを許可する権限の境界を付ける。ロールのアイデンティティポリシーは s3:GetObject を許可しているが、境界は許可していない。バケット example-bucket のバケットポリシーでは s3:GetObject を許可する。

| バケットポリシーの Principal | 境界の暗黙の拒否 | s3:GetObject の結果 |
|---|---|---|
| ロールの ARN（arn:aws:iam::123456789012:role/app-role） | 掛かる | AccessDenied |
| ロールセッションの ARN（arn:aws:sts::123456789012:assumed-role/app-role/my-session） | 掛からない | 取得できる |
| どちらでも、境界に s3:GetObject の明示的な Deny を足した場合 | 明示的な拒否を先に評価する | AccessDenied |

ロールを引き受けてリクエストを出す主体は、実際にはロールの ARN ではなくロールセッションの ARN である。リソースベースのポリシーがロールの ARN に許可した場合、その許可は境界の暗黙の拒否で止まる。セッションの ARN に許可した場合は、セッションに直接許可したことになり、境界の暗黙の拒否では止まらない。

1つ目は、ロールの ARN に許可するバケットポリシーである。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:iam::123456789012:role/app-role"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

2つ目は、1つ目の Principal だけをセッションの ARN に差し替えたものだ。

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "AWS": "arn:aws:sts::123456789012:assumed-role/app-role/my-session"
      },
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::example-bucket/*"
    }
  ]
}
```

境界で確実に止めたいなら、境界のポリシーに Deny を明示する。暗黙の拒否はセッションの ARN への許可に届かないが、明示的な Deny はどのポリシータイプでも先に評価されて拒否になる。SCP（組織全体に上限をかけるポリシー）に書いた明示的な Deny も同じように掛かる。

セッションの ARN を使うには制約がある。ARN には AssumeRole のときに付けるセッション名が入るので、Principal に書くにはセッション名を固定する運用が要る。AWS はリソースベースのポリシーの Principal には、セッションの ARN よりロールの ARN を書くことを勧めている。

`### 2` の「同じアカウントならアイデンティティかリソースのポリシー片方で足りる」は、許可が合わさるかどうかの話だった。ここで見ているのは、合わさった許可に境界が掛かるかどうかであり、論点が違う。
### 5. クロスアカウントの2方向ルール

アカウントをまたぐときは、両側で許可が要る。

呼び出し元のアイデンティティに「このリソースを触ってよい」と書き、リソース側にも「このプリンシパルに許す」と書く。片方だけでは通らない。

ロールを引き受ける形なら、A 側で `sts:AssumeRole` を許可し、B 側の信頼ポリシーで A を信頼する。この2枚が揃って初めて鍵が返る。

SCP は、その SCP が付いたアカウントのプリンシパル（IAM ユーザー、ロール、ルートユーザー）に掛かる。管理アカウントのプリンシパルには掛からない。

B のバケットポリシーで A を許可している形では、掛かるのは A の SCP だけになる。B 側の SCP は、呼び出し元が B のプリンシパルではないので関与しない。

B のロールを `AssumeRole` する形なら話が変わる。引き受けたセッションは B のプリンシパルになるので、そこで B の SCP も掛かる。

### 6. 条件キー

ポリシーには条件を書ける。実務で一番よく使うのは条件だ。

`aws:SourceIp` で接続元を絞る、`aws:PrincipalOrgID` で組織内だけに許す、`aws:MultiFactorAuthPresent` で MFA を要求する、`aws:RequestedRegion` で使えるリージョンを絞る、といった形で使う。

#### 組織外からのアクセスを止めるとき、SCP と `aws:PrincipalOrgID` のどちらを使うか

SCP が縛るのは自組織のアカウントのプリンシパルで、外から来るアクセスには届かない。外を止めるのはリソース側の仕事で、RCP か、リソースベースのポリシーに置く `aws:PrincipalOrgID` の条件が担う。

| | SCP | `aws:PrincipalOrgID` | RCP |
|---|---|---|---|
| 何を縛るか | 自組織アカウントのプリンシパル | そのリソースへ来る呼び出し元 | 対応サービスのリソースへ来る呼び出し元 |
| 書く場所 | 組織（OU・アカウント） | リソースベースのポリシーの条件 | 組織（OU・アカウント） |
| 組織外のプリンシパルに掛かるか | 掛からない | 掛かる | 掛かる |
| 範囲 | アカウント全体 | リソース1つずつ | 対応サービスの全リソース |
| 主な用途 | 使えるサービス・操作・リージョンを絞る | 1つのバケットやキーだけ外に閉じる | 組織全体で外を締める |

既定は RCP にする。アタッチした OU とアカウントの全リソースに一括で掛かるので、新しいバケットにポリシーを書き足さなくてよい。RCP が対応していないサービスと、1つのバケットだけ例外にしたい場面で条件のほうを使う。条件はポリシーごとに書くので、例外を作りやすい。

外を弾く形は、`Principal` を `*` にして、組織 ID と一致しない呼び出し元を `Deny` にする。

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Sid": "DenyOutsideOrganization",
    "Effect": "Deny",
    "Principal": "*",
    "Action": "s3:*",
    "Resource": ["arn:aws:s3:::example-bucket", "arn:aws:s3:::example-bucket/*"],
    "Condition": {
      "StringNotEquals": {"aws:PrincipalOrgID": "o-xxxxxxxxxxxx"},
      "BoolIfExists": {"aws:PrincipalIsAWSService": "false"}
    }
  }]
}
```

`BoolIfExists` の行は飾りではない。`aws:PrincipalOrgID` は組織に属するプリンシパルにしか入らないキーで、AWS のサービスプリンシパルが直接書く経路では欠ける。条件が2つとも真のときだけ拒否するので、この行を外すと CloudTrail のログ配信や S3 のレプリケーションまで止まる。

同じキーはロールの信頼ポリシーにも置ける。組織内のアカウントを列挙せずに `sts:AssumeRole` を許せる。アカウントが増えても、この条件は書き換えなくてよい。

管理アカウントは別に扱う。`aws:PrincipalOrgID` は管理アカウントのプリンシパルにも入るので、組織 ID を条件にしても管理アカウントからのアクセスは通る。管理アカウントが持つリソースには SCP も RCP もかからない。管理アカウントから来るものを弾きたいときは、組織 ID ではなくアカウント ID（`aws:PrincipalAccount`）を条件にする。

### 7. 人が入る経路

人が複数アカウントに入るときは、IAM ユーザーを作らずに IAM Identity Center を使う。外部の IdP と連携して、権限セットをアカウントに割り当てる。

ロールと IdP によるサインインにすれば、キーを配る運用をやめられる。退職や異動のときは IdP 側を止めるだけで、新しいサインインを止められる。すでに引き受けたロールセッションは期限（最大12時間）まで残るので、即座に止めたいときは、そのユーザーの ID を条件にした `Deny` を SCP に入れる。

## 具体例・コード

別アカウント B の S3 バケットを、アカウント A の Lambda から読む場合を、4つの手順で組む。

1. B のバケットポリシーに、A の Lambda 用ロールを `Principal` として `s3:GetObject` を許可する
2. A の Lambda のロールに、そのバケットへの `s3:GetObject` を許可する
3. バケットが KMS で暗号化されているなら、キーポリシーで A のロールに `kms:Decrypt` を許可し、A のロールの IAM ポリシーにも `kms:Decrypt` を足す。キーはカスタマーマネージドキーを使う。`aws/s3` などの AWS マネージドキーはキーポリシーを変えられないので、クロスアカウントでは使えない。この2枚を書く代わりに、鍵の所有者が A のロールへグラントを発行する手もある（[[暗号化と秘密情報の管理]]）
4. A の SCP で S3 が禁止されていないことを確認する。B 側で外からのアクセスを絞りたいなら、RCP も見る

どこか1つ欠けると 403 になる。403 が出たら、欠けているものを順に潰す。3の KMS では、ポリシーで許可するならキーポリシーと IAM ポリシーの2枚が要るので、片方だけ直して終わりにしない。

## つまずきポイント

- 「リソースベースのポリシーを書けば、呼び出し元の許可は要らない」は間違い。別アカウントでは両方要る。
- 「S3 の許可が揃っていれば読める」は間違い。バケットが KMS で暗号化されていると、キーポリシーか自分の IAM ポリシーのどちらかが欠けているだけで読めない。
- 「境界は、リソースベースの許可に対する万能のブレーキだ」は間違い。止まるのは同じアカウント内でロールの ARN に許可した場合で、IAM ユーザーやロールセッションの ARN への許可は通る。
- 「SCP で何かを許可できる」は間違い。SCP は上限を下げるだけで、許可はしない。
- 「アクセスキーを発行して配ればよい」は間違い。ロールで足りる場面が多く、鍵は漏れる前提で扱うものになる。
- 「拒否があっても、許可を足せば直る」は間違い。`Deny` は許可より先に評価されるので、まず `Deny` を探す。
- 「SCP があれば組織外からのアクセスも止まる」は間違い。SCP が掛かるのは自組織のアカウントのプリンシパルで、外のアカウントがバケットポリシーで許可されて来る経路には届かない。
- 「`aws:PrincipalOrgID` の Deny は組織の外だけを弾く」は間違い。AWS のサービスプリンシパルにはこのキーが入らないので、CloudTrail のログ配信のような経路も一緒に止まる。`aws:PrincipalIsAWSService` を条件に足して除外する。
- 「ロールの最大セッションを12時間にすれば、連鎖したセッションも12時間残る」は間違い。連鎖したセッションの最大は1時間で、超える `DurationSeconds` は拒否される。

## 疑問・TODO

- [ ] （実機）本文の境界とリソースベースの許可の競合例を、実アカウントで作って結果を確かめる

## 関連ノート

- [[マルチアカウントのガバナンス]] — SCP・RCP・Control Tower との関係
- [[VPC とネットワークの基礎]] — 権限で止めるのか、経路で止めるのか
- [[つなぎ方の選択]] — ネットワーク側の境界の作り方
- [[暗号化と秘密情報の管理]] — KMS のキーポリシーが同じ評価に入る

## 出典

- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.md
- https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.md
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_elements_principal.md
- https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_condition-keys.md
- https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp.md
- https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_rcps.md
- https://docs.aws.amazon.com/singlesignon/latest/userguide/what-is.md
- https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_scps.md
- https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_authorization_policies.md
