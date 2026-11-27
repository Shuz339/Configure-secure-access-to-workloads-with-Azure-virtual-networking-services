---
lab:
  title: '演習 02: ネットワーク セキュリティ グループの作成と構成'
  module: ガイド付きプロジェクト - Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する
  description: ネットワーク セキュリティ グループとアプリケーション セキュリティ グループを作成して構成します。
  duration: 25 minutes
  level: 300
  islab: true
  primarytopics:
  - Azure
  - Network security groups
  - Application security groups
---

# 演習 02: ネットワーク セキュリティ グループの作成と構成

> **表記について**: 画面上のボタンやメニュー名は、日本語表示の Azure portal の表記を先に、英語表示の表記を括弧内に記載しています。ポータルの更新により表記が多少異なる場合があります。

## シナリオ

あなたの組織では、app-vnet 内のネットワーク トラフィックを厳密に制御する必要があります。要件は次のとおりです。

+ frontend サブネットには、インターネットからアクセスされる Web サーバーがあります。これらのサーバー用に **アプリケーション セキュリティ グループ** (ASG) が必要です。ASG は、グループに属するすべての仮想マシンのネットワーク インターフェイスに関連付けます。これにより、Web サーバーを簡単に管理できるようになります。
+ backend サブネットには、frontend の Web サーバーが使用するデータベース サーバーがあります。このトラフィックを制御するために **ネットワーク セキュリティ グループ** (NSG) が必要です。
+ テスト用に、frontend サブネット (VM1) と backend サブネット (VM2) にそれぞれ仮想マシンを配置します。IT 部門から、これらの **Ubuntu サーバー**をデプロイするための Azure Resource Manager テンプレートが提供されています。

## 習得するスキル

+ ネットワーク セキュリティ グループを作成する
+ ネットワーク セキュリティ グループの規則を作成する
+ ネットワーク セキュリティ グループをサブネットに関連付ける
+ アプリケーション セキュリティ グループを作成し、ネットワーク セキュリティ グループの規則で使用する

## アーキテクチャ図

![仮想ネットワークに関連付けられた ASG と NSG を示す図。](../Media/task-2.png)

## 所要時間の目安: 25 分

## 演習の手順

## 演習用のネットワーク インフラストラクチャを作成する

**注:** この演習では、演習 01 で作成した仮想ネットワークとサブネットが必要です。これらのリソースをデプロイする必要がある場合は、[テンプレート](https://github.com/Shuz339/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/blob/main/Allfiles/Labs/All-Labs/create-vnet-subnets-template.json)が用意されています。

1. ポータル右上のアイコン（**>_**）を使用して **Cloud Shell** セッションを起動します。または、`https://shell.azure.com` に直接アクセスします。

1. **Bash** または **PowerShell** の選択を求められた場合は、**PowerShell** を選択します。

1. この作業ではストレージは不要です。**ストレージ アカウントは必要ありません (No storage account required)** を選択し、ご自身のサブスクリプションを選択して **適用 (Apply)** します。

1. 次のコマンドを使用して、この演習に必要な仮想マシンをデプロイします。

    >**注**: 容量制限によりデプロイが失敗した場合は、テンプレートを編集して "location" の値を変更してください。

   ```powershell
   $RGName = "RG1"

   New-AzResourceGroupDeployment -ResourceGroupName $RGName -TemplateUri https://raw.githubusercontent.com/Shuz339/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/main/Instructions/Labs/azuredeploy.json
   ```

    > **ヒント**: Cloud Shell へのコマンドの貼り付けは、右クリックまたは **Ctrl + Shift + V**（ブラウザーによっては **Ctrl + V**）で行えます。デプロイには数分かかります。`ProvisioningState : Succeeded` と表示されれば成功です。

1. ポータルで `virtual machines`（仮想マシン）を検索して選択します。**VM1** と **VM2** の両方が **実行中 (Running)** であることを確認します。

## アプリケーション セキュリティ グループを作成する

[アプリケーション セキュリティ グループ (ASG)](https://learn.microsoft.com/ja-jp/azure/virtual-network/application-security-groups) を使用すると、似た機能を持つサーバーをグループ化できます。たとえば、アプリケーションをホストしているすべての Web サーバーなどです。

1. ポータルで `Application security groups`（アプリケーション セキュリティ グループ）を検索して選択します。

1. **+ 作成 (+ Create)** を選択し、アプリケーション セキュリティ グループを構成します。

    | プロパティ | 値 |
    | :------------- | :--------------------------- |
    | サブスクリプション (Subscription) | **ご自身のサブスクリプションを選択** |
    | リソース グループ (Resource group) | **RG1** |
    | 名前 (Name) | `app-frontend-asg` |
    | リージョン (Region) | **East US** |

1. **確認および作成 (Review + create)** を選択し、続けて **作成 (Create)** を選択します。

**注**: アプリケーション セキュリティ グループは、既存の仮想ネットワークと同じリージョンに作成します。

**アプリケーション セキュリティ グループを VM のネットワーク インターフェイスに関連付ける**

1. Azure portal で `VM1` を検索して選択します。

1. 左側メニューの **ネットワーク (Networking)**（**ネットワーク設定 (Network settings)**）を開き、**アプリケーション セキュリティ グループ (Application security groups)** タブから **アプリケーション セキュリティ グループの追加 (Add application security groups)** を選択します。

1. **app-frontend-asg** を選択し、**追加 (Add)** を選択します。

## ネットワーク セキュリティ グループを作成して関連付ける

[ネットワーク セキュリティ グループ (NSG)](https://learn.microsoft.com/ja-jp/azure/virtual-network/network-security-groups-overview) は、仮想ネットワーク内のネットワーク トラフィックを保護します。

1. ポータルで `Network security group`（ネットワーク セキュリティ グループ）を検索して選択します。

1. **+ 作成 (+ Create)** を選択し、ネットワーク セキュリティ グループを構成します。

    | プロパティ | 値 |
    | :------------- | :--------------------------- |
    | サブスクリプション (Subscription) | **ご自身のサブスクリプションを選択** |
    | リソース グループ (Resource group) | **RG1** |
    | 名前 (Name) | `app-vnet-nsg` |
    | リージョン (Region) | **East US** |

1. **確認および作成 (Review + create)** を選択し、続けて **作成 (Create)** を選択します。

**NSG を app-vnet の backend サブネットに関連付ける**

NSG は、サブネット、または Azure 仮想マシンに接続された個々のネットワーク インターフェイス（あるいはその両方）に関連付けることができます。

1. **リソースに移動 (Go to resource)** を選択するか、**app-vnet-nsg** リソースに移動します。

1. 左側メニューの **設定 (Settings)** から **サブネット (Subnets)** を選択します。

1. **+ 関連付け (+ Associate)** を選択します。

1. **app-vnet (RG1)** を選択し、続けて **backend** サブネットを選択します。**OK** を選択します。

## ネットワーク セキュリティ グループの規則を作成する

NSG は[セキュリティ規則](https://learn.microsoft.com/ja-jp/azure/virtual-network/network-security-group-how-it-works)を使用して、受信および送信のネットワーク トラフィックをフィルター処理します。

1. ポータル上部の検索ボックスに **Network security groups**（ネットワーク セキュリティ グループ）と入力し、検索結果からネットワーク セキュリティ グループを選択します。

1. ネットワーク セキュリティ グループの一覧から **app-vnet-nsg** を選択します。

1. 左側メニューの **設定 (Settings)** から **受信セキュリティ規則 (Inbound security rules)** を選択します。

1. **+ 追加 (+ Add)** を選択し、受信セキュリティ規則を構成します。

    | プロパティ | 値 |
    | :------------------------------------- | :----------------------------- |
    | ソース (Source) | **Any** |
    | ソース ポート範囲 (Source port ranges) | **\*** |
    | 宛先 (Destination) | **Application security group** |
    | 宛先のアプリケーション セキュリティ グループ (Destination application security group) | **app-frontend-asg** |
    | サービス (Service) | **SSH** |
    | アクション (Action) | **許可 (Allow)** |
    | 優先度 (Priority) | **100** |
    | 名前 (Name) | **AllowSSH** |

1. **追加 (Add)** を選択して規則を作成します。

## オンライン トレーニングでさらに学ぶ

+ [Azure portal を使用してネットワーク セキュリティ グループでネットワーク トラフィックをフィルター処理する](https://learn.microsoft.com/ja-jp/training/modules/filter-network-traffic-network-security-group-using-azure-portal/)。このモジュールでは、Azure portal でネットワーク セキュリティ グループ (NSG) を使用したネットワーク トラフィックのフィルター処理に焦点を当てます。ネットワーク セキュリティを強化するための NSG の作成、構成、適用方法を学びます。
+ [ネットワーク セキュリティ グループとサービス エンドポイントを使用して Azure リソースへのアクセスをセキュリティで保護し、分離する](https://learn.microsoft.com/ja-jp/training/modules/secure-and-isolate-with-nsg-and-service-endpoints/)。このモジュールでは、ネットワーク セキュリティ グループと、ネットワーク接続を制限する方法について学びます。

## 重要なポイント

演習の完了おめでとうございます。主なポイントは次のとおりです。

+ アプリケーション セキュリティ グループを使用すると、仮想マシンを整理し、組織のアプリケーションに基づいてネットワーク セキュリティ ポリシーを定義できます。
+ Azure ネットワーク セキュリティ グループは、Azure 仮想ネットワーク内の Azure リソース間のネットワーク トラフィックをフィルター処理するために使用します。
+ 各仮想ネットワーク サブネットと、仮想マシンの各ネットワーク インターフェイスには、0 個または 1 個のネットワーク セキュリティ グループを関連付けることができます。
+ ネットワーク セキュリティ グループには、Azure リソースへの受信トラフィック、または Azure リソースからの送信トラフィックを許可または拒否するセキュリティ規則が含まれます。
+ 仮想マシンをアプリケーション セキュリティ グループに参加させ、そのアプリケーション セキュリティ グループをネットワーク セキュリティ グループ規則のソースまたは宛先として使用します。
