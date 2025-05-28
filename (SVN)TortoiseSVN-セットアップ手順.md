2025/05/28記載  
### **1. TortoiseSVNのインストール**
#### **1.1 ダウンロード**
1. [公式サイト](https://www.tortoisesvn.net/docs/release/TortoiseSVN_ja/tsvn-quick-start.html)からTortoiseSVNのインストーラーをダウンロード。
2. Windowsのバージョン（32bit/64bit）に適したものを選択。

#### **1.2 インストール**
1. ダウンロードしたインストーラーを実行。
2. ライセンスに同意し、**Next**をクリック。
3. インストールするコンポーネントを選択（通常はデフォルトでOK）。
4. **Install**をクリックしてインストール開始。
5. インストール完了後、**Finish**をクリック。

#### **1.3 言語パックのインストール（日本語化）**
1. [言語パック](https://www.tortoisesvn.net/docs/release/TortoiseSVN_ja/tsvn-quick-start.html)をダウンロード。
2. インストール後、右クリック → **TortoiseSVN → Settings** で言語を変更。

---

### **2. リポジトリのセットアップ**
#### **2.1 ローカルリポジトリの作成**
1. SVN管理したいフォルダを右クリック。
2. **TortoiseSVN → Create repository here** を選択。
3. `trunk/branches/tags` のフォルダ構成を作成。

#### **2.2 リモートリポジトリのチェックアウト**
1. 右クリック → **SVN Checkout** を選択。
2. リポジトリURLを入力（例: `https://svn.example.com/repo`）。
3. チェックアウト先のフォルダを指定し、**OK**をクリック。

---

### **3. 基本的な操作**
#### **3.1 ファイルの追加**
1. 追加したいファイルを右クリック → **SVN Add** を選択。
2. **SVN Commit** で変更をリポジトリに反映。

#### **3.2 更新（Update）**
1. 右クリック → **SVN Update** で最新の変更を取得。

#### **3.3 変更履歴の確認**
1. 右クリック → **TortoiseSVN → Show Log** で履歴を表示。

---

### **4. その他の設定**
#### **4.1 差分の確認**
1. 右クリック → **TortoiseSVN → Diff** で変更点を比較。

#### **4.2 設定の変更**
1. 右クリック → **TortoiseSVN → Settings** で詳細設定を変更。

---

詳細な手順は[公式ドキュメント](https://www.tortoisesvn.net/docs/release/TortoiseSVN_ja/tsvn-quick-start.html)や[解説記事](https://rainbow-engine.com/tortoisesvn-howto-install/)でも確認できます。