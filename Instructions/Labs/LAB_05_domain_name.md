---
lab:
  title: '演習 05: DNS ゾーンの作成と DNS 設定の構成'
  module: ガイド付きプロジェクト - Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する
  description: Azure DNS ゾーンを作成して構成します。
  duration: 20 minutes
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

![仮想ネットワークにリンクされた Azure DNS の図。](../Media/task-5.png)

## 所要時間の目安: 20 分

## 演習の手順

**注:** この演習では、演習 01 で作成した仮想ネットワークとサブネットが必要です。これらのリソースをデプロイする必要がある場合は、[テンプレート](https://github.com/Shuz339/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/blob/main/Allfiles/Labs/All-Labs/create-vnet-subnets-template.json)が用意されています。

## プライベート DNS ゾーンを作成する

[Azure Private DNS](https://learn.microsoft.com/ja-jp/azure/dns/private-dns-overview) は、カスタム DNS ソリューションを追加することなく、仮想ネットワーク内でドメイン名を管理および解決するための、信頼性が高くセキュリティで保護された DNS サービスを提供します。プライベート DNS ゾーンを使用すると、Azure が提供する名前ではなく、独自のカスタム ドメイン名を使用できます。

1. Azure portal で `Private dns zones`（プライベート DNS ゾーン）を検索して選択します。

1. **+ 作成 (+ Create)** を選択し、DNS ゾーンを構成します。

    | プロパティ | 値 |
    | :------------- | :--------------------------- |
    | サブスクリプション (Subscription) | **ご自身のサブスクリプションを選択** |
    | リソース グループ (Resource group) | **RG1** |
    | 名前 (Name) | `private.contoso.com` |
    | リージョン (Region) | **East US** |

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

1. 各仮想マシンについて A レコードが 2 つ自動的に作成されていることを確認します（自動登録の効果です。表示されない場合は **最新の情報に更新 (Refresh)** を選択してください）。

1. **+ 追加 (+ Add)** を選択し、レコード セットを構成します。完了したら **追加 (Add)**（または **OK**）を選択します。

    | プロパティ | 値 |
    | :--------- | :----------- |
    | 名前 (Name) | `backend` |
    | 種類 (Type) | **A** |
    | TTL | **1** |
    | IP アドレス (IP address) | **10.1.1.5** |

**注:** このレコード セットは、app-vnet 内にプライベート IP アドレス 10.1.1.5 を持つ仮想マシンが存在することを想定しています。

## オンライン トレーニングでさらに学ぶ

+ [Azure DNS の概要](https://learn.microsoft.com/ja-jp/training/modules/intro-to-azure-dns/)。このモジュールでは、Azure DNS の機能としくみ、そして組織のニーズを満たすソリューションとして Azure DNS を選択すべき場面について説明します。
+ [Azure DNS でドメインをホストする](https://learn.microsoft.com/ja-jp/training/modules/host-domain-azure-dns/)。このモジュールでは、DNS ゾーンと DNS レコードの作成方法を学びます。

## 重要なポイント

演習の完了おめでとうございます。主なポイントは次のとおりです。

+ Azure DNS は、ドメイン ネーム システム (DNS) のドメイン（DNS ゾーン）をホストおよび管理できるクラウド サービスです。
+ Azure DNS のパブリック ゾーンは、インターネット上の任意のホストから名前解決されることを意図したレコードのドメイン名ゾーン データをホストします。
+ Azure プライベート DNS ゾーンを使用すると、プライベートな Azure リソース用にプライベート DNS ゾーンの名前空間を構成できます。
+ DNS ゾーンは DNS レコードの集まりです。DNS レコードはドメインに関する情報を提供します。

## ラボ終了後: リソースのクリーンアップ

> **重要**: Azure Firewall や仮想マシンは稼働している間、課金が発生します。ご自身のサブスクリプションを使用している場合は、すべての演習が終わったら、リソース グループ **RG1** を削除してください。

1. ポータルで `Resource groups`（リソース グループ）を検索して選択します。

1. **RG1** を選択し、**リソース グループの削除 (Delete resource group)** を選択します。

1. 確認のためリソース グループ名 `RG1` を入力し、**削除 (Delete)** を選択します。
