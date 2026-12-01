---
lab:
  title: '演習 05: DNS ゾーンの作成と DNS 設定の構成'
  module: ガイド付きプロジェクト - Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する
  description: Azure DNS ゾーンを作成して構成します。
  duration: 30 minutes
  level: 300
  islab: true
  primarytopics:
    - Azure
    - Azure DNS
---

# 演習 05: DNS ゾーンの作成と DNS 設定の構成

> **表記について**: 画面上のボタンやメニュー名は、日本語表示の Azure portal の表記を先に、英語表示の表記を括弧内に記載しています。ポータルの更新により表記が多少異なる場合があります。

## シナリオ

あなたの組織では、内部通信に IP アドレスではなくドメイン名を使用するようワークロードに求めています。組織はカスタム DNS ソリューションを追加したくありません。要件は次のとおりです。

+ contoso.com 用の **プライベート DNS ゾーン** が必要です。
+ DNS は app-vnet への **仮想ネットワーク リンク** を使用します。
+ backend サブネット用に新しい **DNS レコード** が必要です。

## 習得するスキル

+ プライベート DNS ゾーンを作成して構成する
+ DNS レコードを作成して構成する
+ 仮想ネットワークの DNS 設定を構成する

## アーキテクチャ図

この演習で作成するのは、次の図のオレンジ色の部分です。

![演習 05 で作成する構成。app-vnet にリンクしたプライベート DNS ゾーン private.contoso.com をオレンジで示す。](../Media/lab-05-architecture.png)

> **日本語版で変更**: 英語版では、コース全体の完成図にこの演習の部分を黄色で強調した図を載せています。日本語版では、前の演習までに作ったものと、この演習で作るもの（オレンジ）だけの図にしています。全体図は[導入](LAB_00_introduction.md)を参照してください。

## 所要時間の目安: 30 分（動作確認を含む）

## 演習の手順

> **注**: この演習では、演習 01 で作成した仮想ネットワークとサブネットが必要です。これらのリソースをデプロイする必要がある場合は、[テンプレート](https://github.com/Shuz339/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/blob/main/Allfiles/Labs/All-Labs/create-vnet-subnets-template.json)が用意されています。

## プライベート DNS ゾーンを作成する

[Azure Private DNS](https://learn.microsoft.com/ja-jp/azure/dns/private-dns-overview) は、カスタム DNS ソリューションを追加することなく、仮想ネットワーク内でドメイン名を管理および解決するための、信頼性が高くセキュリティで保護された DNS サービスを提供します。プライベート DNS ゾーンを使用すると、Azure が提供する名前ではなく、独自のカスタム ドメイン名を使用できます。

1. Azure portal で `Private dns zones`（プライベート DNS ゾーン）を検索して選択します。

1. **+ 作成 (+ Create)** を選択し、DNS ゾーンを構成します。

    | プロパティ | 値 |
    | :------------- | :--------------------------- |
    | サブスクリプション (Subscription) | **ご自身のサブスクリプションを選択** |
    | リソース グループ (Resource group) | **RG1** |
    | 名前 (Name) | `private.contoso.com` |
    | リージョン (Region) | **東日本 (Japan East)** |

    > **ヒント**: プライベート DNS ゾーンはグローバル リソースのため、リージョンはリソース グループの場所が自動的に表示され、変更できない場合があります。その場合はそのまま進めてください。

1. **確認および作成 (Review + create)** を選択し、続けて **作成 (Create)** を選択します。

1. DNS ゾーンのデプロイが完了するのを待ち、**リソースに移動 (Go to resource)** を選択します。

## プライベート DNS ゾーンへの仮想ネットワーク リンクを作成する

プライベート DNS ゾーン内の DNS レコードを解決するには、リソースがそのプライベート ゾーンにリンクされている必要があります。[仮想ネットワーク リンク](https://learn.microsoft.com/ja-jp/azure/dns/private-dns-virtual-network-links)は、仮想ネットワークをプライベート ゾーンに関連付けます。

1. ポータルで、引き続き DNS ゾーン **private.contoso.com** を操作します。

1. 左側メニューの **DNS 管理 (DNS Management)** から **仮想ネットワーク リンク (Virtual network links)** を選択します。

1. **+ 追加 (+ Add)** を選択し、仮想ネットワーク リンクを構成します。

    | プロパティ | 値 |
    | :----------------------- | :---------------- |
    | リンク名 (Link name) | `app-vnet-link` |
    | 仮想ネットワーク (Virtual network) | **app-vnet** |
    | 自動登録を有効にする (Enable auto registration) | **有効 (チェックを入れる)** |

1. **作成 (Create)**（または **OK**）を選択し、デプロイが完了するまで待ちます。必要に応じて **最新の情報に更新 (Refresh)** を選択します。

## DNS レコード セットを作成する

[DNS レコード](https://learn.microsoft.com/ja-jp/azure/dns/dns-zones-records#dns-records)は、DNS ゾーンに関する情報を提供します。

1. ポータルで、引き続き DNS ゾーン **private.contoso.com** を操作します。

1. 左側メニューの **DNS 管理 (DNS Management)** から **レコード セット (Recordsets)** を選択します。

1. VM1 と VM2 の A レコード（`vm1`、`vm2`）が自動的に作成されていることを確認します（自動登録の効果です。表示されない場合は **最新の情報に更新 (Refresh)** を選択してください）。

1. **+ 追加 (+ Add)** を選択し、レコード セットを次の値で構成します。

    | プロパティ | 値 |
    | :--------- | :----------- |
    | 名前 (Name) | `backend` |
    | 種類 (Type) | **A** |
    | TTL | **1** |
    | IP アドレス (IP address) | **10.1.1.5** |

1. **追加 (Add)**（または **OK**）を選択して、レコード セットを作成します。

> **注**: このレコード セットは、app-vnet 内にプライベート IP アドレス 10.1.1.5 を持つ仮想マシンが存在することを想定しています。

## 動作確認: VM からプライベート DNS ゾーンの名前を引けるか確かめる

> **日本語版で追加した手順です**（英語版の手順にはありません）。

## 動作確認 1: VM1 から名前解決する（コマンドの実行）

1. ポータルで `VM1` を開き、**操作 (Operations)** > **コマンドの実行 (Run command)** > **RunShellScript** を選択します。

1. 次のスクリプトを実行します。

    ```bash
    echo "== (A) Azure 提供の DNS (168.63.129.16) に問い合わせる =="
    nslookup vm2.private.contoso.com 168.63.129.16
    nslookup backend.private.contoso.com 168.63.129.16
    echo "== (B) VM が普段使っている DNS サーバーに問い合わせる =="
    nslookup vm2.private.contoso.com
    ```

1. 次の結果になることを確認します。

    | テスト | 期待される結果 |
    | :-- | :-- |
    | (A) vm2.private.contoso.com | `10.1.1.4`（自動登録された VM2 のレコード） |
    | (A) backend.private.contoso.com | `10.1.1.5`（手動で作成したレコード） |
    | (B) vm2.private.contoso.com | `** server can't find ...: NXDOMAIN`（名前が見つからない） |

## 動作確認 2: (B) で名前が引けなかった理由を確かめる

1. ポータルで **app-vnet** を開き、**設定 (Settings)** > **DNS サーバー (DNS servers)** を選択します。

1. **カスタム (Custom)** が選ばれ、`1.1.1.1` と `1.0.0.1` が設定されていることを確認します。これは演習 02 のテンプレートで設定されたものです。

    > **ポイント**: プライベート DNS ゾーンに答えられるのは、Azure 提供の DNS（仮想 IP アドレス `168.63.129.16`）だけです。VM が 1.1.1.1 のような外部の DNS サーバーを使っていると、仮想ネットワーク リンクを作成してもプライベート DNS ゾーンの名前は解決できません。(A) のように `168.63.129.16` を明示すると解決できたのはこのためです。

    > 実務では、仮想ネットワークの DNS サーバーを **既定 (Azure 提供) (Default (Azure-provided))** にするのが基本です。Azure 上の VM で独自の DNS サーバー（Active Directory のドメイン コントローラーなど）を動かす場合は、その DNS サーバーのフォワーダー（転送先）を `168.63.129.16` にします。オンプレミスから Azure のプライベート DNS ゾーンの名前を引く場合は、`168.63.129.16` に直接届かないため、Azure DNS Private Resolver の受信エンドポイントを経由させます。Private Endpoint を使うときにも同じことが起きるため、よくあるつまずきどころです。

## 動作確認 3: （発展・時間があれば）DNS サーバーを Azure 提供に戻して確認する

1. **app-vnet** の **DNS サーバー (DNS servers)** で **既定 (Azure 提供) (Default (Azure-provided))** を選択し、**保存 (Save)** を選択します。

1. DNS サーバーの変更を VM に反映させるため、**VM1** の **概要 (Overview)** で **再起動 (Restart)** を選択し、**実行中 (Running)** に戻るまで待ちます。

1. もう一度 **コマンドの実行** で `nslookup vm2.private.contoso.com` を実行し、DNS サーバーを指定しなくても `10.1.1.4` が返ることを確認します。

    > **注**: この変更を行うと、VM の DNS 問い合わせは `168.63.129.16` に送られるようになり、演習 03 のネットワーク規則 **AllowDns**（`1.1.1.1` 宛て）は使われなくなります。`168.63.129.16` への通信はルート テーブルの影響を受けず、ファイアウォールを通りません。

## 重要なポイント

演習の完了おめでとうございます。主なポイントは次のとおりです。

+ Azure DNS は、ドメイン ネーム システム (DNS) のドメイン（DNS ゾーン）をホストおよび管理できるクラウド サービスです。
+ Azure DNS のパブリック ゾーンは、インターネット上の任意のホストから名前解決されることを意図したレコードのドメイン名ゾーン データをホストします。
+ Azure プライベート DNS ゾーンを使用すると、プライベートな Azure リソース用にプライベート DNS ゾーンの名前空間を構成できます。
+ DNS ゾーンは DNS レコードの集まりです。DNS レコードはドメインに関する情報を提供します。

## オンライン トレーニングでさらに学ぶ

+ [Azure DNS の概要](https://learn.microsoft.com/ja-jp/training/modules/intro-to-azure-dns/)。このモジュールでは、Azure DNS の機能としくみ、そして組織のニーズを満たすソリューションとして Azure DNS を選択すべき場面について説明します。
+ [Azure DNS でドメインをホストする](https://learn.microsoft.com/ja-jp/training/modules/host-domain-azure-dns/)。このモジュールでは、DNS ゾーンと DNS レコードの作成方法を学びます。

## ラボ終了後: リソースのクリーンアップ

> **重要**: Azure Firewall や仮想マシンは稼働している間、課金が発生します。ご自身のサブスクリプションを使用している場合は、すべての演習が終わったら、リソース グループ **RG1** を削除してください。

1. ポータルで `Resource groups`（リソース グループ）を検索して選択します。

1. **RG1** を選択し、**リソース グループの削除 (Delete resource group)** を選択します。

1. 確認のためリソース グループ名 `RG1` を入力し、**削除 (Delete)** を選択します。

これですべての演習が終わりました。おつかれさまでした。

<!-- page-nav -->

---

[← 前へ: 演習 04: ネットワーク ルーティングの構成](LAB_04_route.md)　｜　[コンテンツ一覧に戻る](../../index.html)
