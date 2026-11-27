---
demo:
    title: 'デモ: Azure Firewall の作成と構成'
    module: 'ガイド付きプロジェクト - Azure 仮想ネットワーク サービスを使用してワークロードへのセキュリティで保護されたアクセスを構成する'
---
## デモ – Azure Firewall の作成と構成

**注:** Azure Firewall のデプロイには数分かかることがあります。

このデモでは、Azure Firewall について確認します。
Azure Firewall とファイアウォール ポリシーを確認して作成します。

1. [補足スライド] デモを始める前に、Azure Firewall とは何かを確認します。
2. Azure portal にアクセスします。
3. Azure Firewall を作成します。
4. **基本 (Basics)** タブで、入力しながら ⓘ アイコンを使って利用可能な構成オプションを説明します。
5. その他は既定値のまま、**確認および作成 (Review + create)** を選択します。
6. デプロイが完了したらファイアウォール リソースに移動し、概要ページを確認します。

### アプリケーション規則を構成する

1. [補足スライド] Azure Firewall ポリシーの規則

これは www.google.com への送信アクセスを許可するアプリケーション規則です。

1. 作成したファイアウォール ポリシーに移動します。
2. **アプリケーション規則 (Application rules)** を選択します。
3. **規則コレクションの追加 (Add a rule collection)** を選択します。
4. **名前 (Name)** に「App-Coll01」と入力します。
5. **優先度 (Priority)** に「200」と入力します。
6. **規則コレクションのアクション (Rule collection action)** で **許可 (Allow)** を選択します。
7. **規則 (Rules)** の **名前 (Name)** に「Allow-Google」と入力します。
8. **ソースの種類 (Source type)** で **IP アドレス (IP address)** を選択します。
9. **ソース (Source)** に「10.0.2.0/24」と入力します。
10. **プロトコル:ポート (Protocol:port)** に「http, https」と入力します。
11. **宛先の種類 (Destination Type)** で **FQDN** を選択します。
12. **宛先 (Destination)** に「www.google.com」と入力します。
13. **追加 (Add)** を選択します。

Azure Firewall には、既定で許可されるインフラストラクチャ FQDN の組み込み規則コレクションが含まれています。これらの FQDN はプラットフォーム固有のものであり、ほかの目的には使用できません。詳しくは「インフラストラクチャ FQDN」を参照してください。

### ネットワーク規則を構成する

これは 2 つの IP アドレスのポート 53 (DNS) への送信アクセスを許可するネットワーク規則です。

1. **ネットワーク規則 (Network rules)** を選択します。
2. **規則コレクションの追加 (Add a rule collection)** を選択します。
3. **名前 (Name)** に「Net-Coll01」と入力します。
4. **優先度 (Priority)** に「200」と入力します。
5. **規則コレクションのアクション (Rule collection action)** で **許可 (Allow)** を選択します。
6. **規則コレクション グループ (Rule collection group)** で **DefaultNetworkRuleCollectionGroup** を選択します。
7. **規則 (Rules)** の **名前 (Name)** に「Allow-DNS」と入力します。
8. **ソースの種類 (Source type)** で **IP アドレス (IP Address)** を選択します。
9. **ソース (Source)** に「10.0.2.0/24」と入力します。
10. **プロトコル (Protocol)** で **UDP** を選択します。
11. **宛先ポート (Destination Ports)** に「53」と入力します。
12. **宛先の種類 (Destination type)** で **IP アドレス (IP address)** を選択します。
13. **宛先 (Destination)** に「209.244.0.3, 209.244.0.4」と入力します。これらは CenturyLink が運用するパブリック DNS サーバーです。
14. **追加 (Add)** を選択します。

>**注**: これで受講者は LAB_03 を実施できます。
