---
title: VPC とネットワークの基礎
aliases: [VPC とネットワークの基礎, VPC, サブネット, ルートテーブル, セキュリティグループ, NAT ゲートウェイ, VPC エンドポイント]
domain: web
tags: [aws, network, vpc, subnet, routing, security-group, nat]
created: 2026-11-14
updated: 2026-12-17
status: growing
prerequisites: [IP アドレスと CIDR, ルーティングの基礎, NAT の考え方, DNS の基礎]
related: ["[[VPC の前提知識]]", "[[DNS と名前解決]]", "[[つなぎ方の選択]]", "[[ロードバランサの使い分け]]"]
sources:
  - https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.md
  - https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.md
  - https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.md
  - https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.md
  - https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.md
  - https://docs.aws.amazon.com/vpc/latest/userguide/endpoint-services-overview.md
  - https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html
  - https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html
  - https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-comparison.html
  - https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html
  - https://aws.amazon.com/ec2/pricing/on-demand/
  - https://docs.aws.amazon.com/cur/latest/userguide/cur-data-transfers-charges.html
---

# VPC とネットワークの基礎

## ひとことで

VPC はリージョン内に切った仮想ネットワークで、通信できるかどうかは「経路があるか（ルートテーブル）」と「フィルタで許可されているか（セキュリティグループとネットワーク ACL）」で決まる。

## 使いどころ

AWS 上のシステムは、ほとんどが VPC の上で動く。構成を決めるときも障害を調べるときも、サブネットの切り方、経路の通し方、外部から届くかどうかを判断するには、この基礎が欠かせない。

コンテナや Kubernetes を使う場合も、EKS（標準の VPC CNI）では Pod に VPC の IP がそのまま振られるので、VPC のネットワークの理解が曖昧だと、Pod の IP がどこから届くのかが分からず、Service や Ingress の経路も追えない。

## 前提となる知識

IP アドレスと CIDR、ルーティング、NAT、DNS の基礎は [[VPC の前提知識]] にまとめた。先にそちらを読んでおく前提で書いている。

| 用語 | 一言の説明 |
|---|---|
| IP アドレスと CIDR | アドレスの範囲を表す書き方。VPC とサブネットの範囲を決める。接続先と範囲が重複すると経路を通せない。 |
| ルーティング | 「どこ宛のパケットをどこへ送るか」を決める表。VPC の要。 |
| NAT の考え方 | プライベートな IP のまま外に出る仕組み。 |
| DNS の基礎 | 名前から IP を引く仕組み。VPC の中にも用意されている（[[DNS と名前解決]]）。 |

## 本体の解説

![[assets/web/vpc-subnet-routing.svg]]

### 1. VPC とサブネット

VPC はリージョン内に1つ以上の CIDR ブロックで作る仮想ネットワークで、その中をサブネットで区切る。

サブネットは AZ（アベイラビリティゾーン）に紐づく。1つのサブネットが複数の AZ にまたがることはないので、冗長化するなら AZ の数だけサブネットを作る。

パブリックとプライベートの違いは名前ではなく経路で決まる。サブネットのルートテーブルにインターネットゲートウェイへの経路があればパブリックで、なければプライベートとなる。

### 2. ルートテーブル

ルートテーブルはサブネットに関連付ける。行は「宛先 CIDR」と「ターゲット（IGW、NAT ゲートウェイ、Transit Gateway、VPC ピアリングなど）」の組で書く。

VPC 内の通信はローカルルートで自動的に通る。それ以外の宛先は、明示的に足さないと通らない。逆に言えば、足し忘れが「つながらない」の大半を占める。

同じ VPC の中でも、サブネットごとに別のルートテーブルを当てられる。片方のサブネットだけ外部に出せる構成は、このルートテーブルの分け方で作る。

### 3. 外とつなぐための装置

| 装置 | 役割 | 置き場所 |
|---|---|---|
| インターネットゲートウェイ | パブリックサブネットと外部をつなぐ | VPC に1つ |
| NAT ゲートウェイ | プライベートサブネットから外への通信を中継する（送信元 IP は NAT のものになる。外からの通信開始は不可） | ゾーン型はパブリックサブネットに AZ ごと、リージョン型は VPC に1つ |
| VPC エンドポイント | AWS のサービスへ、インターネットを経由せずに届く | ゲートウェイ型はルートテーブル、インターフェイス型はサブネット内の ENI |

従来のゾーン型 NAT ゲートウェイは1つの AZ の中にしか存在しない。1つだけ置くと、他の AZ のサブネットもその NAT を経路に使うため、その AZ が落ちたときに外への通信が止まる。そこで AZ ごとに置き、ルートテーブルも AZ ごとに分ける。

2025年11月からは、リージョン型（Regional NAT Gateway）も選べる。VPC に1つ作れば、ワークロードがある AZ に自動で広がるので、AZ ごとに作る手間とパブリックサブネットが要らなくなる。ただしプライベート NAT（インターネットに出ない NAT）には使えず、その用途ではゾーン型を使い続ける。

NAT インスタンスは EC2 の上で動く自前の NAT で、可用性はインスタンスの置き方とフェイルオーバーのスクリプトで決まり、料金はインスタンスの時間単価とタイプ・サイズで決まる。NAT ゲートウェイは AZ ごとに冗長化され、帯域は最大 100 Gbps まで広がり、管理は AWS が行い、料金は台数・稼働時間・処理データ量で決まる。リージョン型は AZ ごとに時間課金され、ワークロードのない AZ からは自動で引き上げられて請求も止まる。


VPC エンドポイントには2種類ある。ゲートウェイ型は S3 と DynamoDB 向けで、ルートテーブルに経路を足して使う。インターフェイス型は ENI を作る方式で、セキュリティグループが適用される。PrivateLink はこのインターフェイス型の仕組みを使っている。

ゲートウェイ型が対応するのは S3 と DynamoDB の2つで、ルートテーブルに経路を足す形になる。インターフェイス型は PrivateLink を使う形で、S3 と DynamoDB 以外の対応サービスの多くはこの形になる。このほかに、通信を機器に通す Gateway Load Balancer エンドポイントと、単体のリソースを公開する resource エンドポイントがある。


### 4. 通信を絞る2段

セキュリティグループはインスタンス（ENI）単位で、ステートフル（戻りの通信は自動で許可）で、許可ルールしか書けない。

ネットワーク ACL はサブネット単位で、ステートレス（戻りも明示的に許可する）で、拒否ルールも書ける。

実務では、細かい許可はセキュリティグループで設定し、ネットワーク ACL は「この IP 範囲は丸ごと拒否」のような粗い制御に使う分担が一般的だ。

ACL のルールは番号の小さい順に評価され、最初に一致したルールで許可か拒否が決まる。そのため、広い許可を小さい番号に置くと、後ろに書いた拒否は効かない。

### 5. DNS と VPC

VPC の Route 53 Resolver は、プライマリ CIDR の先頭アドレスに +2 したアドレスで動く。+1 がルーター用である理由は [[VPC の前提知識]] にある。この Resolver は VPC の中からしか使えない。

詳細は [[DNS と名前解決]] に分けた。

### 6. 料金が膨らむところ

NAT ゲートウェイには、時間あたりの料金と、処理したデータ量あたりの料金がかかる。別の AZ にあるリソースとの通信にも、データ転送料金がかかる。

コストを下げたいときは、まず NAT を通るデータを減らせないかを疑う（S3 や DynamoDB 宛てはゲートウェイ型エンドポイントに逃がす、など）。次に、AZ を跨ぐ通信を減らせないかを見る。

AZ をまたぐ通信は、送る側と受ける側の両方に $0.01/GB のデータ転送料金がかかる。同じ AZ の中でプライベート IP を使う通信は課金されない。NAT ゲートウェイとインスタンスが別の AZ にある場合も、この AZ 間の料金が発生する。


## 具体例・コード

最小の構成を組み立てるときの順番。

1. VPC の CIDR を決める（例: 10.0.0.0/16）
2. AZ の数だけパブリックとプライベートのサブネットを切る（例: /24 ずつ）
3. パブリック側のルートテーブルに `0.0.0.0/0 → IGW` を入れる
4. プライベート側に `0.0.0.0/0 → NAT ゲートウェイ` を入れる（ゾーン型なら、同じ AZ の NAT を向ける）
5. セキュリティグループで、必要なポートだけ許可する

## つまずきポイント

- 「パブリックサブネットという名前を付ければ外部に出られる」は間違い。決めているのはルートテーブル。
- 「ネットワーク ACL はステートフルだ」は間違い。戻りの通信も明示的に許可しないと落ちる。
- 「ゾーン型の NAT ゲートウェイを1つ置けば冗長化できる」は間違い。その AZ が落ちると、全 AZ の外向き通信が止まる。
- 「CIDR が重複した VPC 同士もつなげる」は間違い。ピアリングでも Transit Gateway でも、重複した範囲には経路を通せない。
- 「エンドポイントはタダで速くなるものだ」は間違い。ゲートウェイ型は無料だが、インターフェイス型は AZ ごとの時間課金とデータ処理料金がかかる。
- 「NAT インスタンスのほうが NAT ゲートウェイより高可用」は間違い。NAT インスタンスはフェイルオーバーをスクリプトで組む必要があり、NAT ゲートウェイは AZ ごとに冗長化される。
- 「AZ 間の通信は片側だけ課金される」は間違い。送る側と受ける側の両方に $0.01/GB がかかる。

## 疑問・TODO


## 関連ノート

- [[DNS と名前解決]] — VPC 内の名前解決と、オンプレとの連携
- [[つなぎ方の選択]] — VPC 同士やオンプレをつなぐ手段
- [[ロードバランサの使い分け]] — 受け口をどこに置くか
- [[VPC の前提知識]] — CIDR、最長一致、NAT の土台

## 出典

- https://docs.aws.amazon.com/vpc/latest/userguide/what-is-amazon-vpc.md
- https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Route_Tables.md
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.md
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.md
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.md
- https://docs.aws.amazon.com/vpc/latest/userguide/endpoint-services-overview.md
- https://docs.aws.amazon.com/vpc/latest/privatelink/vpc-endpoints.html
- https://docs.aws.amazon.com/vpc/latest/privatelink/gateway-endpoints.html
- https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-comparison.html
- https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateways-regional.html
- https://aws.amazon.com/ec2/pricing/on-demand/
- https://docs.aws.amazon.com/cur/latest/userguide/cur-data-transfers-charges.html
