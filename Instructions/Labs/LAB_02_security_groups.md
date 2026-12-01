---
lab:
  title: '演習 02: ネットワーク セキュリティ グループの作成と構成'
  module: ガイド付きプロジェクト - Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する
  description: ネットワーク セキュリティ グループとアプリケーション セキュリティ グループを作成して構成します。
  duration: 35 minutes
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

この演習で作成するのは、次の図のオレンジ色の部分です。

![演習 02 で作成する構成。VM1 と VM2、app-frontend-asg、backend サブネットに関連付けた app-vnet-nsg をオレンジで示す。](../Media/lab-02-architecture.png)

> **日本語版で変更**: 英語版では、コース全体の完成図にこの演習の部分を黄色で強調した図を載せています。日本語版では、前の演習までに作ったものと、この演習で作るもの（オレンジ）だけの図にしています。全体図は[導入](LAB_00_introduction.md)を参照してください。

## 所要時間の目安: 35 分（動作確認を含む）

## 演習の手順

## 演習用のネットワーク インフラストラクチャを作成する

**注:** この演習では、演習 01 で作成した仮想ネットワークとサブネットが必要です。これらのリソースをデプロイする必要がある場合は、[テンプレート](https://github.com/Shuz339/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/blob/main/Allfiles/Labs/All-Labs/create-vnet-subnets-template.json)が用意されています。

1. ポータル右上のアイコン（**>_**）を使用して **Cloud Shell** セッションを起動します。または、`https://shell.azure.com` に直接アクセスします。

1. **Bash** または **PowerShell** の選択を求められた場合は、**PowerShell** を選択します。

1. この作業ではストレージは不要です。**ストレージ アカウントは必要ありません (No storage account required)** を選択し、ご自身のサブスクリプションを選択して **適用 (Apply)** します。

1. 次のコマンドを使用して、この演習に必要な仮想マシンをデプロイします。

   ```powershell
   $RGName = "RG1"

   New-AzResourceGroupDeployment -ResourceGroupName $RGName -TemplateUri https://raw.githubusercontent.com/Shuz339/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/main/Instructions/Labs/azuredeploy.json
   ```

    > **ヒント**: Cloud Shell へのコマンドの貼り付けは、右クリックまたは **Ctrl + Shift + V**（ブラウザーによっては **Ctrl + V**）で行えます。デプロイには数分かかります。`ProvisioningState : Succeeded` と表示されれば成功です。

    > **ヒント**: Cloud Shell を使うのはこの手順だけです。成功を確認したら、Cloud Shell は閉じてかまいません（演習 03 以降は使いません）。デプロイは Azure 側で実行されているので、途中で閉じてしまっても止まりません。その場合は、リソース グループ **RG1** の **設定 (Settings)** > **デプロイ (Deployments)** で、状態が **成功 (Succeeded)** になっていることを確認してください。

    > **注（日本語版で変更）**: リソースの作成には **ARM テンプレート**（Azure Resource Manager テンプレート。作成するリソースとその設定を記述したファイル）を使用します。上のコマンドは、このテンプレートを読み込んでデプロイしています。このテンプレートは **東日本 (Japan East)** に、VM サイズ **Standard_DS1_v2** の VM を 2 台 (VM1、VM2) 作成します。本コースの受講環境では Azure Policy により、次のとおり制限されています。<br>・リージョン: **東日本 (Japan East)** のみ<br>・VM サイズ: **Standard_DS1_v2**、**Standard_D2s_v3**、**Standard_D2s_v5**、**Standard_B1s**、**Standard_B2s** のみ（それ以外のサイズは `RequestDisallowedByPolicy` エラーで作成できません）

    > 容量不足（`SkuNotAvailable` や `AllocationFailed`）でデプロイが失敗した場合は、リージョンではなく VM サイズを変えて再実行します。コマンドの末尾に `-vmSize Standard_B2s` のように、上記の許可サイズを付けてください。

1. ポータルで `virtual machines`（仮想マシン）を検索して選択します。**VM1** と **VM2** の両方が **実行中 (Running)** であることを確認します。

1. **app-vnet** を開き、**設定 (Settings)** > **ピアリング (Peerings)** で、演習 01 で作成したピアリングが **接続済み (Connected)** のまま残っていることを確認します。

    > **注**: このテンプレートは app-vnet を上書きする形でデプロイします（VM のほかに、app-vnet の DNS サーバーを `1.1.1.1` / `1.0.0.1` に設定します）。ピアリングが消えていたり **切断済み (Disconnected)** になっていたりした場合は、演習 01 の「仮想ネットワーク間のピアリングを構成する」をもう一度行ってください。

## アプリケーション セキュリティ グループを作成する

[アプリケーション セキュリティ グループ (ASG)](https://learn.microsoft.com/ja-jp/azure/virtual-network/application-security-groups) を使用すると、似た機能を持つサーバーをグループ化できます。たとえば、アプリケーションをホストしているすべての Web サーバーなどです。

1. ポータルで `Application security groups` を検索し、**アプリケーションのセキュリティ グループ (Application security groups)** を選択します。

    > **ヒント**: 一般的な名称は「アプリケーション セキュリティ グループ」ですが、日本語表示のポータルでは「**アプリケーションのセキュリティ グループ**」と表示されます。

1. **+ 作成 (+ Create)** を選択し、アプリケーション セキュリティ グループを構成します。

    | プロパティ | 値 |
    | :------------- | :--------------------------- |
    | サブスクリプション (Subscription) | **ご自身のサブスクリプションを選択** |
    | リソース グループ (Resource group) | **RG1** |
    | 名前 (Name) | `app-frontend-asg` |
    | リージョン (Region) | **東日本 (Japan East)** |

1. **確認および作成 (Review + create)** を選択し、続けて **作成 (Create)** を選択します。

**注**: アプリケーション セキュリティ グループは、既存の仮想ネットワークと同じリージョンに作成します。

## アプリケーション セキュリティ グループを VM のネットワーク インターフェイスに関連付ける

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
    | リージョン (Region) | **東日本 (Japan East)** |

1. **確認および作成 (Review + create)** を選択し、続けて **作成 (Create)** を選択します。

## NSG を app-vnet の backend サブネットに関連付ける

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

## 動作確認: NSG が効いているか確かめる

> **日本語版で追加した手順です**（英語版の手順にはありません）。

この後の演習でも、確認には次の 2 つの方法を使います。

| 方法 | 何が分かるか | 特徴 |
| :-- | :-- | :-- |
| **コマンドの実行 (Run command)** | VM の中から実際に通信してみた**結果** | SSH もパスワードも不要。ポータルから VM 内でコマンドを実行できます |
| **Network Watcher** と NIC の診断 | その通信が**なぜ**許可・拒否されるのか（どの規則・どのルートか） | 実際には通信せず、設定を評価します。数秒で結果が出ます |

> **注**: この VM のパスワードはテンプレートで自動生成されるため、受講生には分かりません。また、演習 04 のあとはパブリック IP への SSH がつながらなくなります（理由は演習 04 で説明します）。そのため、このラボでは SSH ではなく **コマンドの実行** を使います。

## 動作確認 1: どの NSG 規則が適用されているかを見る

1. ポータル上部の検索ボックスに `VM2-nic` と入力し、検索結果の **リソース (Resources)** に表示される **VM2-nic** を選択します。

1. 左側メニューの **ヘルプ (Help)** から **有効なセキュリティ ルール (Effective security rules)** を選択します。

    > **ヒント**: 有効なセキュリティ ルールは、VM に実際に適用されている規則をその場で集計して表示するため、読み込みに少し時間がかかります（数十秒程度）。画面が空のままでも、しばらく待ってください。表示されない場合は、**最新の情報に更新 (Refresh)** を選択します。

1. 画面上部の **関連付けられた NSG (Associated NSGs)** に **app-vnet-nsg (サブネット)** と表示されていることを確認します。VM2-nic には、backend サブネットに関連付けた NSG が効いている、という意味です。

1. 画面下部の一覧で **app-vnet-nsg** を選択します。その NSG の受信規則と送信規則が表示されます。

1. 受信規則に、作成した **AllowSSH** と、既定の規則 **AllowVnetInBound**、**AllowAzureLoadBalancerInBound**、**DenyAllInBound** が並んでいることを確認します。

    > **ヒント**: 規則は、一覧の NSG 名を選択するまで表示されません。また、受講環境によっては、一覧に Azure Virtual Network Manager の構成（`_` で始まる長い名前など）も並ぶことがあります。ここでは **app-vnet-nsg** を選択してください。

1. 同様に、検索ボックスで `VM1-nic` を検索して開き、**有効なセキュリティ ルール** を表示します。VM1 がある frontend サブネットには NSG を関連付けていないため、**関連付けられた NSG** に NSG が表示されないことを確認します。

    > **考えてみよう**: AllowSSH の宛先は **app-frontend-asg**（VM1）ですが、この NSG は **backend** サブネットにしか関連付けていません。NSG はそれが関連付けられたサブネットや NIC を通る通信にしか評価されないので、この規則が VM1 宛ての通信に使われることはありません。実務で VM1 への SSH を ASG で制御したい場合は、frontend サブネット（または VM1 の NIC）にも NSG を関連付けます。

## 動作確認 2: VM1 から VM2 へ実際に通信する（コマンドの実行）

1. ポータルで `VM1` を検索して選択します。

1. 左側メニューの **操作 (Operations)** から **コマンドの実行 (Run command)** を選択し、**RunShellScript** を選択します。

1. 次のスクリプトを貼り付けて **実行 (Run)** を選択します。結果が表示されるまで 30 秒〜1 分ほどかかります。

    ```bash
    echo "== ping VM2 (10.1.1.4) =="
    ping -c 3 10.1.1.4
    echo "== TCP 22 (SSH) to VM2 =="
    nc -zv -w 3 10.1.1.4 22
    ```

1. 次の結果になることを確認します。

    | テスト | 期待される結果 |
    | :-- | :-- |
    | ping | `3 packets transmitted, 3 received` |
    | nc | `Connection to 10.1.1.4 22 port [tcp/ssh] succeeded!`（**[stderr]** 欄に表示されます） |

    > **ポイント**: VM1 → VM2 の通信は、既定の規則 **AllowVnetInBound**（仮想ネットワーク内の通信を許可）で許可されています。NSG は「何も書かなければ全部遮断」ではなく、**既定の規則**があることを確認しましょう。

## 動作確認 3: インターネットから VM2 への通信が拒否されるかを見る（IP フロー検証）

VM2 にはパブリック IP アドレスが付いていますが、backend の NSG がインターネットからの通信を遮断しているはずです。実際に外から攻撃するわけにはいかないので、Network Watcher で評価します。

1. ポータルで `Network Watcher` を検索して選択します。

1. 左側メニューの **ネットワーク診断ツール (Network diagnostic tools)** から **IP フロー検証 (IP flow verify)** を選択します。

1. 次の値を入力し、**確認 (Verify IP flow)** を選択します。

    | プロパティ | 値 |
    | :-- | :-- |
    | 仮想マシン (Virtual machine) | **VM2** |
    | ネットワーク インターフェイス (Network interface) | **VM2-nic** |
    | プロトコル (Protocol) | **TCP** |
    | 方向 (Direction) | **受信 (Inbound)** |
    | ローカル IP アドレス (Local IP address) | `10.1.1.4` |
    | ローカル ポート (Local port) | `22` |
    | リモート IP アドレス (Remote IP address) | `203.0.113.10`（インターネット上のアドレスの例） |
    | リモート ポート (Remote port) | `60000` |

1. 結果が **アクセスが拒否されました (Access denied)**、規則が **DenyAllInBound** になることを確認します。

1. **リモート IP アドレス** を `10.1.0.4`（VM1）に変えてもう一度確認し、**アクセスが許可されました (Access allowed)**、規則が **AllowVnetInBound** になることを確認します。

    > **ヒント**: Network Watcher は、仮想ネットワークを作成したリージョンで自動的に有効になります（リソース グループ **NetworkWatcherRG**）。一覧に見つからない場合は、Network Watcher の画面で **東日本 (Japan East)** を有効にしてください。

## 重要なポイント

演習の完了おめでとうございます。主なポイントは次のとおりです。

+ アプリケーション セキュリティ グループを使用すると、仮想マシンを整理し、組織のアプリケーションに基づいてネットワーク セキュリティ ポリシーを定義できます。
+ Azure ネットワーク セキュリティ グループは、Azure 仮想ネットワーク内の Azure リソース間のネットワーク トラフィックをフィルター処理するために使用します。
+ 各仮想ネットワーク サブネットと、仮想マシンの各ネットワーク インターフェイスには、0 個または 1 個のネットワーク セキュリティ グループを関連付けることができます。
+ ネットワーク セキュリティ グループには、Azure リソースへの受信トラフィック、または Azure リソースからの送信トラフィックを許可または拒否するセキュリティ規則が含まれます。
+ 仮想マシンをアプリケーション セキュリティ グループに参加させ、そのアプリケーション セキュリティ グループをネットワーク セキュリティ グループ規則のソースまたは宛先として使用します。

## オンライン トレーニングでさらに学ぶ

+ [Azure portal を使用してネットワーク セキュリティ グループでネットワーク トラフィックをフィルター処理する](https://learn.microsoft.com/ja-jp/training/modules/filter-network-traffic-network-security-group-using-azure-portal/)。このモジュールでは、Azure portal でネットワーク セキュリティ グループ (NSG) を使用したネットワーク トラフィックのフィルター処理に焦点を当てます。ネットワーク セキュリティを強化するための NSG の作成、構成、適用方法を学びます。
+ [ネットワーク セキュリティ グループとサービス エンドポイントを使用して Azure リソースへのアクセスをセキュリティで保護し、分離する](https://learn.microsoft.com/ja-jp/training/modules/secure-and-isolate-with-nsg-and-service-endpoints/)。このモジュールでは、ネットワーク セキュリティ グループと、ネットワーク接続を制限する方法について学びます。

<!-- page-nav -->

---

[← 前へ: 演習 01: 仮想ネットワークの作成と構成](LAB_01_virtual_networks.md)　｜　[コンテンツ一覧に戻る](../../index.html)　｜　[次へ: 演習 03: Azure Firewall の作成と構成 →](LAB_03_firewall.md)
