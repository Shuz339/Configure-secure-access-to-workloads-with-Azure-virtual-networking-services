# Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する（日本語版ラボ手順）

このリポジトリは、Microsoft Learning が公開している
[Configure-secure-access-to-workloads-with-Azure-virtual-networking-services](https://github.com/MicrosoftLearning/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services)
のラボ手順を、研修用に日本語へ翻訳したものです。

> **注意**: 本リポジトリは Microsoft の公式翻訳ではありません。研修での利用を目的とした非公式の日本語訳です。内容に差異がある場合は原文（英語）を正としてください。原文は MIT ライセンスで公開されています（[LICENSE](LICENSE) を参照）。

**ラボ手順の HTML 版（読みやすい表示）: [https://shuz339.github.io/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/](https://shuz339.github.io/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/)**

## 受講者の皆さまへ: ラボの進め方

最初に **導入** のページでシナリオと全体図を確認し、演習は **01 から順番に** 実施してください。後の演習は、前の演習で作成したリソースを使用します。

| # | 演習 | 所要時間 | 内容 |
| --- | --- | --- | --- |
| 00 | [導入: コースのシナリオと全体のアーキテクチャ](Instructions/Labs/LAB_00_introduction.md) | 10 分 | シナリオ、完成するアーキテクチャの全体図、演習の進め方 |
| 01 | [仮想ネットワークの作成と構成](Instructions/Labs/LAB_01_virtual_networks.md) | 20 分 | VNet、サブネット、VNet ピアリング |
| 02 | [ネットワーク セキュリティ グループの作成と構成](Instructions/Labs/LAB_02_security_groups.md) | 35 分 | VM のデプロイ、ASG、NSG、セキュリティ規則 |
| 03 | [Azure Firewall の作成と構成](Instructions/Labs/LAB_03_firewall.md) | 30 分 | Azure Firewall、ファイアウォール ポリシー、アプリケーション規則 / ネットワーク規則 |
| 04 | [ネットワーク ルーティングの構成](Instructions/Labs/LAB_04_route.md) | 30 分 | ルート テーブル、ユーザー定義ルート |
| 05 | [DNS ゾーンの作成と DNS 設定の構成](Instructions/Labs/LAB_05_domain_name.md) | 30 分 | プライベート DNS ゾーン、仮想ネットワーク リンク、レコード セット |

### 動作確認の手順について（日本語版で追加）

英語版の手順には、設定した内容を確かめる手順がありません。日本語版では、各演習の最後に **「動作確認」** の節を追加しています。所要時間はこの確認を含めた目安です。

- **コマンドの実行 (Run command)**: ポータルから VM1 の中でコマンドを実行し、実際の通信結果を確かめます（SSH・パスワード不要）。
- **Network Watcher**（IP フロー検証、次ホップ）と NIC の **有効なセキュリティ規則** / **有効なルート**: 通信が「なぜ」許可・拒否されるのか、どのルートを通るのかを確かめます。

演習 03 と演習 04 では同じ確認を行います。ルート テーブルを関連付ける前と後で、結果がどう変わるかを比べてください。

### ファイアウォールの配置について（日本語版で変更）

英語版（公式）のラボでは、Azure Firewall を app-vnet（スポーク）側に配置しており、演習 01 で作る hub-vnet のファイアウォール用サブネットが使われないままになっています。日本語版では、ハブ アンド スポークの本来の設計どおり、ファイアウォール（`hub-firewall`）を **hub-vnet（ハブ）** に配置し、app-vnet の通信をピアリング経由でハブのファイアウォールに向けます。そのため、演習 01 のピアリングで「転送されたトラフィックの受信を許可する」を有効にします。

> Applied Skills の評価では、日本語版ではなく評価の課題に書かれた指示に従ってください。

### 事前に確認すること

- **共同作成者 (Contributor)** 以上のロールが割り当てられた Azure サブスクリプションが必要です。
- ブラウザーで [Azure portal](https://portal.azure.com) にサインインできることを確認してください。
- 手順中のボタン名・メニュー名は「日本語表示の表記 (英語表示の表記)」の形式で併記しています。ポータルの表示言語はどちらでも進められます。
- 指定のない設定項目は、すべて **既定値のまま** にしてください。
- すべてのリソースは、リソース グループ **RG1**、リージョン **東日本 (Japan East)** に作成します（**日本語版で変更**: 英語版は East US。本コースの受講環境は Azure Policy で東日本以外のリージョンを使用できません）。

### 演習で作成する主なリソース

| 演習 | リソース名 |
| --- | --- |
| 01 | `app-vnet`（frontend: 10.1.0.0/24、backend: 10.1.1.0/24）、`hub-vnet`（AzureFirewallSubnet: 10.0.0.0/26）、ピアリング `app-vnet-to-hub` / `hub-to-app-vnet` |
| 02 | `VM1`、`VM2`（テンプレートでデプロイ）、`app-frontend-asg`、`app-vnet-nsg` |
| 03 | `hub-firewall`（hub-vnet の AzureFirewallSubnet に配置）、`fw-policy`、`fwpip` |
| 04 | `app-vnet-firewall-rt`、ルート `outbound-firewall` |
| 05 | `private.contoso.com`、`app-vnet-link`、A レコード `backend` |

### ラボ終了後

Azure Firewall や仮想マシンは稼働している間、料金が発生します。ご自身のサブスクリプションで実施した場合は、すべての演習終了後に **リソース グループ RG1 を削除** してください（手順は演習 05 の最後に記載しています）。

## 講師向け資料（デモ）

| デモ |
| --- |
| [受講者用教材とラボ環境](Instructions/Demos/DEMO_00_Introduction.md) |
| [仮想ネットワークとピアリングの作成と構成](Instructions/Demos/DEMO_01_virtual_networks.md) |
| [ネットワーク セキュリティ グループの作成と構成](Instructions/Demos/DEMO_02_security_groups.md) |
| [Azure Firewall の作成と構成](Instructions/Demos/DEMO_03_firewall.md) |
| [ネットワーク ルーティングの作成と構成](Instructions/Demos/DEMO_04_route.md) |
| [Azure DNS の作成と構成](Instructions/Demos/DEMO_05_domain_name.md) |

## ファイル構成

- `Instructions/Labs/` … 演習の手順（日本語）と VM デプロイ用テンプレート (`azuredeploy.json`)
- `Instructions/Demos/` … 講師用デモ手順（日本語）
- `Instructions/Media/` … アーキテクチャ図
- `Allfiles/Labs/All-Labs/` … 前提リソースを再作成するための ARM テンプレート
