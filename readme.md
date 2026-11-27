# Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する（日本語版ラボ手順）

このリポジトリは、Microsoft Learning が公開している
[Configure-secure-access-to-workloads-with-Azure-virtual-networking-services](https://github.com/MicrosoftLearning/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services)
のラボ手順を、研修用に日本語へ翻訳したものです。

> **注意**: 本リポジトリは Microsoft の公式翻訳ではありません。研修での利用を目的とした非公式の日本語訳です。内容に差異がある場合は原文（英語）を正としてください。原文は MIT ライセンスで公開されています（[LICENSE](LICENSE) を参照）。

**ラボ手順の HTML 版（読みやすい表示）: [https://shuz339.github.io/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/](https://shuz339.github.io/Configure-secure-access-to-workloads-with-Azure-virtual-networking-services/)**

## 受講者の皆さまへ: ラボの進め方

演習は **01 から順番に** 実施してください。後の演習は、前の演習で作成したリソースを使用します。

| # | 演習 | 所要時間 | 内容 |
| --- | --- | --- | --- |
| 01 | [仮想ネットワークの作成と構成](Instructions/Labs/LAB_01_virtual_networks.md) | 20 分 | VNet、サブネット、VNet ピアリング |
| 02 | [ネットワーク セキュリティ グループの作成と構成](Instructions/Labs/LAB_02_security_groups.md) | 25 分 | VM のデプロイ、ASG、NSG、セキュリティ規則 |
| 03 | [Azure Firewall の作成と構成](Instructions/Labs/LAB_03_firewall.md) | 25 分 | Azure Firewall、ファイアウォール ポリシー、アプリケーション規則 / ネットワーク規則 |
| 04 | [ネットワーク ルーティングの構成](Instructions/Labs/LAB_04_route.md) | 20 分 | ルート テーブル、ユーザー定義ルート |
| 05 | [DNS ゾーンの作成と DNS 設定の構成](Instructions/Labs/LAB_05_domain_name.md) | 20 分 | プライベート DNS ゾーン、仮想ネットワーク リンク、レコード セット |

### 事前に確認すること

- **共同作成者 (Contributor)** 以上のロールが割り当てられた Azure サブスクリプションが必要です。
- ブラウザーで [Azure portal](https://portal.azure.com) にサインインできることを確認してください。
- 手順中のボタン名・メニュー名は「日本語表示の表記 (英語表示の表記)」の形式で併記しています。ポータルの表示言語はどちらでも進められます。
- 指定のない設定項目は、すべて **既定値のまま** にしてください。
- すべてのリソースは、リソース グループ **RG1**、リージョン **East US** に作成します。

### 演習で作成する主なリソース

| 演習 | リソース名 |
| --- | --- |
| 01 | `app-vnet`（frontend: 10.1.0.0/24、backend: 10.1.1.0/24）、`hub-vnet`（AzureFirewallSubnet: 10.0.0.0/26）、ピアリング `app-vnet-to-hub` / `hub-to-app-vnet` |
| 02 | `VM1`、`VM2`（テンプレートでデプロイ）、`app-frontend-asg`、`app-vnet-nsg` |
| 03 | `AzureFirewallSubnet`（app-vnet: 10.1.63.0/26）、`app-vnet-firewall`、`fw-policy`、`fwpip` |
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
