---
lab:
  title: '演習 03: Azure Firewall の作成と構成'
  module: ガイド付きプロジェクト - Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する
  description: Azure Firewall を作成して構成します。
  duration: 30 minutes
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

+ 共有サービスとして **hub-vnet**（ハブ）に Azure Firewall を配置し、app-vnet（スポーク）の通信を検査できるようにします。
+ アプリケーションへのアクセス管理に役立つ **ファイアウォール ポリシー** を構成します。
+ ファイアウォール ポリシーの **アプリケーション規則** が必要です。この規則により、アプリケーションが Azure DevOps にアクセスしてアプリケーション コードを更新できるようにします。
+ ファイアウォール ポリシーの **ネットワーク規則** が必要です。この規則により、DNS による名前解決を許可します。

## 習得するスキル

+ Azure Firewall を作成する
+ ファイアウォール ポリシーを作成して構成する
+ アプリケーション規則コレクションを作成する
+ ネットワーク規則コレクションを作成する

## アーキテクチャ図

この演習で作成するのは、次の図のオレンジ色の部分です。

![演習 03 で作成する構成。hub-vnet の AzureFirewallSubnet に配置した hub-firewall、fw-policy、パブリック IP fwpip をオレンジで示す。](../Media/lab-03-architecture.png)

> **日本語版で変更**: 英語版では、コース全体の完成図にこの演習の部分を黄色で強調した図を載せています。日本語版では、前の演習までに作ったものと、この演習で作るもの（オレンジ）だけの図にしています。全体図は[導入](LAB_00_introduction.md)を参照してください。

## 所要時間の目安: 30 分（動作確認を含む）

## 演習の手順

> **日本語版で変更（重要）**: 英語版（公式）の手順では、app-vnet に 2 つ目の AzureFirewallSubnet（10.1.63.0/26）を作り、ファイアウォールを **app-vnet（スポーク）側** に配置しています。しかし、その場合は演習 01 で作った hub-vnet の AzureFirewallSubnet が最後まで使われず、「共有サービスをハブに集める」というハブ アンド スポークの考え方とも食い違います。そのため日本語版では、ファイアウォールを **hub-vnet（ハブ）の AzureFirewallSubnet** に配置し、名前も **hub-firewall** にしています。

> **Applied Skills の評価を受ける方へ**: 評価では、日本語版ではなく**評価の課題に書かれた指示**（配置する仮想ネットワーク、リソース名など）に従ってください。

## この演習の前に確認すること

1. **hub-vnet** を開き、**設定 (Settings)** > **サブネット (Subnets)** で、演習 01 で作成した **AzureFirewallSubnet**（10.0.0.0/26）があることを確認します。ファイアウォールはこのサブネットに配置します。

    > **ポイント**: Azure Firewall は、**AzureFirewallSubnet** という名前の、/26 以上のサブネットにしか配置できません。演習 01 でハブにこのサブネットを用意したのは、このためです。

## Azure Firewall を作成する

1. ポータル上部の検索ボックスに **Firewall**（ファイアウォール）と入力し、検索結果から **ファイアウォール (Firewalls)** を選択します。

1. **+ 作成 (+ Create)** を選択します。

1. 次の表の値を使用してファイアウォールを作成します。指定されていないプロパティはすべて既定値を使用します。

    | プロパティ | 値 |
    | :----------------------- | :------------------------------------------------ |
    | リソース グループ (Resource group) | **RG1** |
    | 名前 (Name) | **hub-firewall** |
    | リージョン (Region) | **東日本 (Japan East)** |
    | ファイアウォール SKU (Firewall SKU) | **Standard** |
    | ファイアウォール管理 (Firewall management) | **ファイアウォール ポリシーを使用してこのファイアウォールを管理する (Use a Firewall Policy to manage this firewall)** |
    | ファイアウォール ポリシー (Firewall policy) | **新規追加 (Add new)** を選択 |
    | ポリシー名 (Policy name) | **fw-policy** |
    | リージョン (Region) | **東日本 (Japan East)** |
    | ポリシー レベル (Policy Tier) | **Standard** |
    | 仮想ネットワークの選択 (Choose a virtual network) | **既存のものを使用 (Use existing)** |
    | 仮想ネットワーク (Virtual network) | **hub-vnet** (RG1) |
    | パブリック IP アドレス (Public IP address) | **新規追加 (Add new)**: **fwpip** |
    | ファイアウォール管理 NIC を有効にする (Enable Firewall Management NIC) | **チェックを外す** |

    [ファイアウォールの作成について詳しくはこちら](https://learn.microsoft.com/ja-jp/azure/firewall/tutorial-firewall-deploy-portal)。

1. **確認および作成 (Review + create)** を選択し、続けて **作成 (Create)** を選択します。

    >**注**: Azure Firewall のデプロイには数分（10 分程度）かかることがあります。デプロイの完了を待つ間に、次の「ファイアウォール ポリシーを更新する」に進んでもかまいません。

## ファイアウォール ポリシーを更新する

1. ポータルで `Firewall Policies`（ファイアウォール ポリシー）を検索して選択します。

1. **fw-policy** を選択します。

## アプリケーション規則を追加する

1. 左側メニューの **Rules** から **アプリケーション規則 (Application rules)** を選択し、**規則コレクションの追加 (Add a rule collection)** を選択します。

1. アプリケーション規則コレクションを、次の値で構成します。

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

1. **追加 (Add)** を選択して、アプリケーション規則コレクションを作成します。

    > **ヒント**: 規則の追加は数分かかります。ポータル右上の通知で完了を確認してから、次のネットワーク規則を追加してください。前の追加が終わる前に次の変更を行うと、エラーで失敗することがあります。

> **注**: **AllowAzurePipelines** 規則により、Web アプリケーションは Azure Pipelines にアクセスできます。この規則は、Web アプリケーションから Azure DevOps サービスと Azure の Web サイトへのアクセスを許可します。

## ネットワーク規則を追加する

1. 左側メニューの **Rules** から **ネットワーク規則 (Network rules)** を選択し、**規則コレクションの追加 (Add a rule collection)** を選択します。

1. ネットワーク規則コレクションを、次の値で構成します。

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

1. **追加 (Add)** を選択して、ネットワーク規則コレクションを作成します。

## ファイアウォールとファイアウォール ポリシーの状態を確認する

1. ポータルで **Firewall**（ファイアウォール）を検索して選択します。

1. **hub-firewall** を表示し、**プロビジョニング状態 (Provisioning state)** が **成功 (Succeeded)** になっていることを確認します。数分かかる場合があります。

1. ポータルで **Firewall policies**（ファイアウォール ポリシー）を検索して選択します。

1. **fw-policy** を表示し、**プロビジョニング状態 (Provisioning state)** が **成功 (Succeeded)** になっていることを確認します。数分かかる場合があります。

1. **fw-policy** の左側メニューの **Rules** から **アプリケーション規則 (Application rules)** を選択し、**app-vnet-fw-rule-collection** が表示されていることを確認します。

1. 同じく **ネットワーク規則 (Network rules)** を選択し、**app-vnet-fw-nrc-dns** が表示されていることを確認します。表示されていない場合は、「ネットワーク規則を追加する」の手順をもう一度行います。

## 動作確認: ファイアウォールを作っただけで通信は制御されるか

> **日本語版で追加した手順です**（英語版の手順にはありません）。演習 04 で同じ確認をもう一度行い、結果を比べます。

ファイアウォール ポリシーでは、Azure DevOps (`dev.azure.com`) など一部の宛先だけを許可しました。では、この時点で VM1 から許可していないサイトに接続するとどうなるでしょうか。

1. **hub-firewall** の **概要 (Overview)** で **プライベート IP アドレス (Private IP address)** を確認します（例: `10.0.0.4`）。hub-vnet の AzureFirewallSubnet（10.0.0.0/26）のアドレスになっていることも確かめましょう。演習 04 でも使うので記録しておきます。

1. ポータルで `VM1` を開き、**操作 (Operations)** > **コマンドの実行 (Run command)** > **RunShellScript** を選択します。

1. 次のスクリプトを実行します。

    ```bash
    echo "== https://dev.azure.com (許可した宛先) =="
    curl -sS -o /dev/null -w "HTTP %{http_code}\n" --max-time 10 https://dev.azure.com
    echo "== https://www.bing.com (許可していない宛先) =="
    curl -sS -o /dev/null -w "HTTP %{http_code}\n" --max-time 10 https://www.bing.com
    ```

1. **どちらも** `HTTP 200` や `HTTP 302` などの 3 桁の数字が表示され、接続できることを確認します。許可していない `www.bing.com` にも接続できますが、**この時点ではこれが想定どおりの結果です**。理由は次の手順（次ホップ）で確かめます。

1. ポータルで `Network Watcher` を開き、**ネットワーク診断ツール (Network diagnostic tools)** > **次ホップ (Next hop)** を選択します。次の値で **次ホップ (Next hop)** を選択します。

    | プロパティ | 値 |
    | :-- | :-- |
    | 仮想マシン (Virtual machine) | **VM1** |
    | ネットワーク インターフェイス (Network interface) | **VM1-nic** |
    | 送信元 IP アドレス (Source IP address) | `10.1.0.4` |
    | 宛先 IP アドレス (Destination IP address) | `1.1.1.1` |

1. **次ホップの種類 (Next hop type)** が **インターネット (Internet)** になっていることを確認します。

    > **ポイント**: ファイアウォールは「作っただけ」では通信を制御しません。VM の通信はまだファイアウォールを通らず、VM のパブリック IP から直接インターネットに出ています。app-vnet の通信を、ピアリングを経由してハブのファイアウォールに向けるのが、次の演習 04 のルート テーブルです。

## 重要なポイント

演習の完了おめでとうございます。主なポイントは次のとおりです。

+ Azure Firewall は、Azure 仮想ネットワーク リソースを受信および送信の脅威から保護するクラウドベースのセキュリティ サービスです。
+ Azure ファイアウォール ポリシーは、NAT 規則、ネットワーク規則、アプリケーション規則のコレクションを 1 つ以上含むリソースです。
+ ネットワーク規則は、IP アドレス、ポート、プロトコルに基づいてトラフィックを許可または拒否します。
+ アプリケーション規則は、完全修飾ドメイン名 (FQDN)、URL、HTTP/HTTPS プロトコルに基づいてトラフィックを許可または拒否します。

## オンライン トレーニングでさらに学ぶ

+ [Azure Firewall の概要](https://learn.microsoft.com/ja-jp/training/modules/introduction-azure-firewall/)。このモジュールでは、Azure Firewall の機能、規則、デプロイ オプション、管理について学びます。
+ [Azure Firewall Manager の概要](https://learn.microsoft.com/ja-jp/training/modules/intro-to-azure-firewall-manager/)。このモジュールでは、Azure Firewall Manager がクラウドベースのセキュリティ境界に対して一元的なセキュリティ ポリシーとルート管理をどのように提供するかを学びます。

<!-- page-nav -->

---

[← 前へ: 演習 02: ネットワーク セキュリティ グループの作成と構成](LAB_02_security_groups.md)　｜　[コンテンツ一覧に戻る](../../index.html)　｜　[次へ: 演習 04: ネットワーク ルーティングの構成 →](LAB_04_route.md)
