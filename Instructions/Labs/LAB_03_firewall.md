---
lab:
  title: '演習 03: Azure Firewall の作成と構成'
  module: ガイド付きプロジェクト - Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する
  description: Azure Firewall を作成して構成します。
  duration: 25 minutes
  level: 300
  islab: true
  primarytopics:
    - Azure
    - Azure Firewall
---

# 演習 03: Azure Firewall の作成と構成

> **表記について**: 画面上のボタンやメニュー名は、日本語表示の Azure portal の表記を先に、英語表示の表記を括弧内に記載しています。ポータルの更新により表記が多少異なる場合があります。

## シナリオ

あなたの組織では、アプリケーションの仮想ネットワークに対して一元化されたネットワーク セキュリティが必要です。アプリケーションの利用が増えるにつれ、よりきめ細かなアプリケーション レベルのフィルター処理と高度な脅威保護が必要になります。また、アプリケーションは Azure DevOps パイプラインから継続的に更新される見込みです。要件は次のとおりです。

+ app-vnet のセキュリティを強化するために Azure Firewall が必要です。
+ アプリケーションへのアクセス管理に役立つ **ファイアウォール ポリシー** を構成します。
+ ファイアウォール ポリシーの **アプリケーション規則** が必要です。この規則により、アプリケーションが Azure DevOps にアクセスしてアプリケーション コードを更新できるようにします。
+ ファイアウォール ポリシーの **ネットワーク規則** が必要です。この規則により、DNS による名前解決を許可します。

## 習得するスキル

+ Azure Firewall を作成する
+ ファイアウォール ポリシーを作成して構成する
+ アプリケーション規則コレクションを作成する
+ ネットワーク規則コレクションを作成する

## アーキテクチャ図

![ファイアウォールとルート テーブルを持つ仮想ネットワークを示す図。](../Media/task-3.png)

## 所要時間の目安: 25 分

## 演習の手順

## 既存の仮想ネットワークに Azure Firewall 用サブネットを作成する

1. ポータル上部の検索ボックスに **Virtual networks**（仮想ネットワーク）と入力し、検索結果から **仮想ネットワーク (Virtual networks)** を選択します。

1. **app-vnet** を選択します。

1. **サブネット (Subnets)** を選択します。

1. **+ サブネット (+ Subnet)** を選択します。

1. 次の情報を入力し、**保存 (Save)**（または **追加 (Add)**）を選択します。

    | プロパティ | 値 |
    | :------------ | :---------------------- |
    | 名前 (Name) | **AzureFirewallSubnet** |
    | アドレス範囲 (Address range) | **10.1.63.0/26** |

    > **ヒント**: **サブネットの目的 (Subnet purpose)** で **Azure Firewall** を選択すると、名前が自動的に **AzureFirewallSubnet** に設定されます。

**注**: その他の設定はすべて既定値のままにします。

## Azure Firewall を作成する

1. ポータル上部の検索ボックスに **Firewall**（ファイアウォール）と入力し、検索結果から **ファイアウォール (Firewalls)** を選択します。

1. **+ 作成 (+ Create)** を選択します。

1. 次の表の値を使用してファイアウォールを作成します。指定されていないプロパティはすべて既定値を使用します。

    | プロパティ | 値 |
    | :----------------------- | :------------------------------------------------ |
    | リソース グループ (Resource group) | **RG1** |
    | 名前 (Name) | **app-vnet-firewall** |
    | リージョン (Region) | **East US** |
    | ファイアウォール SKU (Firewall SKU) | **Standard** |
    | ファイアウォール管理 (Firewall management) | **ファイアウォール ポリシーを使用してこのファイアウォールを管理する (Use a Firewall Policy to manage this firewall)** |
    | ファイアウォール ポリシー (Firewall policy) | **新規追加 (Add new)** を選択 |
    | ポリシー名 (Policy name) | **fw-policy** |
    | リージョン (Region) | **East US** |
    | ポリシー レベル (Policy Tier) | **Standard** |
    | 仮想ネットワークの選択 (Choose a virtual network) | **既存のものを使用 (Use existing)** |
    | 仮想ネットワーク (Virtual network) | **app-vnet** (RG1) |
    | パブリック IP アドレス (Public IP address) | **新規追加 (Add new)**: **fwpip** |
    | ファイアウォール管理 NIC を有効にする (Enable Firewall Management NIC) | **チェックを外す** |

    [ファイアウォールの作成について詳しくはこちら](https://learn.microsoft.com/ja-jp/azure/firewall/tutorial-firewall-deploy-portal)。

1. **確認および作成 (Review + create)** を選択し、続けて **作成 (Create)** を選択します。

    >**注**: Azure Firewall のデプロイには数分（10 分程度）かかることがあります。デプロイの完了を待つ間に、次の「ファイアウォール ポリシーを更新する」に進んでもかまいません。

## ファイアウォール ポリシーを更新する

1. ポータルで `Firewall Policies`（ファイアウォール ポリシー）を検索して選択します。

1. **fw-policy** を選択します。

## アプリケーション規則を追加する

1. 左側メニューの **設定 (Settings)** から **アプリケーション規則 (Application rules)** を選択し、**規則コレクションの追加 (Add a rule collection)** を選択します。

1. アプリケーション規則コレクションを構成し、**追加 (Add)** を選択します。

    | プロパティ | 値 |
    | :--------------------- | :---------------------------------------- |
    | 名前 (Name) | `app-vnet-fw-rule-collection` |
    | 規則コレクションの種類 (Rule collection type) | **アプリケーション (Application)** |
    | 優先度 (Priority) | `200` |
    | 規則コレクションのアクション (Rule collection action) | **許可 (Allow)** |
    | 規則コレクション グループ (Rule collection group) | **DefaultApplicationRuleCollectionGroup** |
    | 規則の名前 (Name) | `AllowAzurePipelines` |
    | ソースの種類 (Source type) | **IP アドレス (IP address)** |
    | ソース (Source) | `10.1.0.0/23` |
    | プロトコル (Protocol) | `https` |
    | 宛先の種類 (Destination type) | **FQDN** |
    | 宛先 (Destination) | `dev.azure.com, azure.microsoft.com` |

**注**: **AllowAzurePipelines** 規則により、Web アプリケーションは Azure Pipelines にアクセスできます。この規則は、Web アプリケーションから Azure DevOps サービスと Azure の Web サイトへのアクセスを許可します。

## ネットワーク規則を追加する

1. 左側メニューの **設定 (Settings)** から **ネットワーク規則 (Network rules)** を選択し、**規則コレクションの追加 (Add a rule collection)** を選択します。

1. ネットワーク規則を構成し、**追加 (Add)** を選択します。

    | プロパティ | 値 |
    | :--------------------- | :------------------------------------ |
    | 名前 (Name) | `app-vnet-fw-nrc-dns` |
    | 規則コレクションの種類 (Rule collection type) | **ネットワーク (Network)** |
    | 優先度 (Priority) | `200` |
    | 規則コレクションのアクション (Rule collection action) | **許可 (Allow)** |
    | 規則コレクション グループ (Rule collection group) | **DefaultNetworkRuleCollectionGroup** |
    | 規則の名前 (Rule) | **AllowDns** |
    | ソースの種類 (Source type) | **IP アドレス (IP address)** |
    | ソース (Source) | `10.1.0.0/23` |
    | プロトコル (Protocol) | **UDP** |
    | 宛先ポート (Destination ports) | `53` |
    | 宛先の種類 (Destination type) | **IP アドレス (IP address)** |
    | 宛先 (Destination addresses) | **1.1.1.1, 1.0.0.1** |

## ファイアウォールとファイアウォール ポリシーの状態を確認する

1. ポータルで **Firewall**（ファイアウォール）を検索して選択します。

1. **app-vnet-firewall** を表示し、**プロビジョニング状態 (Provisioning state)** が **成功 (Succeeded)** になっていることを確認します。数分かかる場合があります。

1. ポータルで **Firewall policies**（ファイアウォール ポリシー）を検索して選択します。

1. **fw-policy** を表示し、**プロビジョニング状態 (Provisioning state)** が **成功 (Succeeded)** になっていることを確認します。数分かかる場合があります。

## オンライン トレーニングでさらに学ぶ

+ [Azure Firewall の概要](https://learn.microsoft.com/ja-jp/training/modules/introduction-azure-firewall/)。このモジュールでは、Azure Firewall の機能、規則、デプロイ オプション、管理について学びます。
+ [Azure Firewall Manager の概要](https://learn.microsoft.com/ja-jp/training/modules/intro-to-azure-firewall-manager/)。このモジュールでは、Azure Firewall Manager がクラウドベースのセキュリティ境界に対して一元的なセキュリティ ポリシーとルート管理をどのように提供するかを学びます。

## 重要なポイント

演習の完了おめでとうございます。主なポイントは次のとおりです。

+ Azure Firewall は、Azure 仮想ネットワーク リソースを受信および送信の脅威から保護するクラウドベースのセキュリティ サービスです。
+ Azure ファイアウォール ポリシーは、NAT 規則、ネットワーク規則、アプリケーション規則のコレクションを 1 つ以上含むリソースです。
+ ネットワーク規則は、IP アドレス、ポート、プロトコルに基づいてトラフィックを許可または拒否します。
+ アプリケーション規則は、完全修飾ドメイン名 (FQDN)、URL、HTTP/HTTPS プロトコルに基づいてトラフィックを許可または拒否します。
