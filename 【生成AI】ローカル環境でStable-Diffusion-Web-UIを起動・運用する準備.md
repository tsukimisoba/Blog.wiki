<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>薫さん、SourceTreeでAUTOMATIC1111のリポジトリをクローンした後の「次の導入ステップ」は、<strong>ローカル環境でStable Diffusion Web UIを起動・運用する準備</strong>になります。以下に、SourceTreeと連携しながら進める手順を詳細にご案内します。</p>
<hr />
<h2>🧱 次の導入ステップ：ローカル起動準備</h2>
<h3>① Python環境の確認（3.10.x）</h3>
<ul>
<li>PowerShellで以下を実行：</li>
</ul>
<pre><code class="language-powershell">python --version
</code></pre>
<ul>
<li><code>Python 3.10.x</code> が表示されればOK。3.11以降は非推奨です。</li>
</ul>
<hr />
<h3>② 必要なモデルファイルの配置</h3>
<ol>
<li><a href="https://civitai.com/">Civitai</a> などから <code>.safetensors</code> または <code>.ckpt</code> モデルをダウンロード</li>
<li>以下のフォルダに配置：</li>
</ol>
<pre><code>stable-diffusion-webui\models\Stable-diffusion\
</code></pre>
<ol start="3">
<li>メカ系リアル化なら：
<ul>
<li><code>MechaMix</code></li>
<li><code>RealisticVision</code></li>
<li><code>AnimeMechaFusion</code> などがおすすめ</li>
</ul>
</li>
</ol>
<hr />
<h3>③ 起動設定ファイルの編集（SourceTreeで管理可能）</h3>
<ol>
<li><code>webui-user.bat</code> を VSCode または SourceTreeの「外部エディタ」で開く</li>
<li>以下のように編集（例：VRAM節約＋日本語UI）：</li>
</ol>
<pre><code class="language-bat">set COMMANDLINE_ARGS=--medvram --xformers --theme dark --api
</code></pre>
<hr />
<h3>④ PowerShellで起動</h3>
<pre><code class="language-powershell">cd C:\AI\stable-diffusion-webui
python launch.py
</code></pre>
<ul>
<li>初回は依存ライブラリのインストールが走ります（数分かかります）</li>
<li>起動後、ブラウザで <code>http://127.0.0.1:7860</code> にアクセス</li>
</ul>
<hr />
<h2>🔄 SourceTreeでの運用ポイント</h2>

操作 | 目的
-- | --
Pull | GitHubの最新更新（UI改善・バグ修正）を取得
Commit | 自分の設定変更（webui-user.batなど）を記録
Branch | 拡張機能用のブランチ切り替え（例：dev, gradio）
Log | どの拡張がいつ追加されたかを履歴で確認


<hr />
<p>次は、<strong>拡張機能のおすすめ一覧</strong>や、<strong>LoRAモデルの導入とGit管理方法</strong>もご案内できます。どこまで進めましょうか？</p>
<!--EndFragment --></BODY></HTML>薫さん、SourceTreeでAUTOMATIC1111のリポジトリをクローンした後の「次の導入ステップ」は、**ローカル環境でStable Diffusion Web UIを起動・運用する準備**になります。以下に、SourceTreeと連携しながら進める手順を詳細にご案内します。

---

## 🧱 次の導入ステップ：ローカル起動準備

### ① Python環境の確認（3.10.x）
- PowerShellで以下を実行：
```powershell
python --version
```
- `Python 3.10.x` が表示されればOK。3.11以降は非推奨です。

---

### ② 必要なモデルファイルの配置

1. [[Civitai](https://civitai.com/)](https://civitai.com/) などから `.safetensors` または `.ckpt` モデルをダウンロード
2. 以下のフォルダに配置：
```
stable-diffusion-webui\models\Stable-diffusion\
```
3. メカ系リアル化なら：
   - `MechaMix`
   - `RealisticVision`
   - `AnimeMechaFusion` などがおすすめ

---

### ③ 起動設定ファイルの編集（SourceTreeで管理可能）

1. `webui-user.bat` を VSCode または SourceTreeの「外部エディタ」で開く
2. 以下のように編集（例：VRAM節約＋日本語UI）：
```bat
set COMMANDLINE_ARGS=--medvram --xformers --theme dark --api
```

---

### ④ PowerShellで起動

```powershell
cd C:\AI\stable-diffusion-webui
python launch.py
```

- 初回は依存ライブラリのインストールが走ります（数分かかります）
- 起動後、ブラウザで `http://127.0.0.1:7860` にアクセス

---

## 🔄 SourceTreeでの運用ポイント

| 操作 | 目的 |
|------|------|
| `Pull` | GitHubの最新更新（UI改善・バグ修正）を取得 |
| `Commit` | 自分の設定変更（`webui-user.bat`など）を記録 |
| `Branch` | 拡張機能用のブランチ切り替え（例：`dev`, `gradio`） |
| `Log` | どの拡張がいつ追加されたかを履歴で確認 |

---

## 🧩 拡張機能の導入（Git管理対象）

1. `extensions-builtin` や `extensions` フォルダに追加
2. Gitで管理したい場合は、SourceTreeで `Commit` → `Push`（GitHub連携時）

---

## ✅ まとめ：SourceTree × AUTOMATIC1111の理想的な運用

| ツール | 役割 |
|--------|------|
| SourceTree | Git操作（更新・履歴・拡張管理） |
| PowerShell | 起動・モデル管理 |
| VSCode | 設定ファイル編集（`launch.py`, `webui-user.bat`） |

---

次は、**拡張機能のおすすめ一覧**や、**LoRAモデルの導入とGit管理方法**もご案内できます。どこまで進めましょうか？