<HTML><HEAD></HEAD><BODY><!--StartFragment --><p><strong>✅ AUTOMATIC1111でメカ画像生成をテストするための最小構成とおすすめ拡張機能・モデル一覧（GitHub Markdown形式）</strong></p>
<hr />
<h2>✅ 前提：ローカル環境でのテスト目的</h2>
<p>AUTOMATIC1111 Web UIを使って、<strong>メカ系画像の生成テスト</strong>を行うための最小構成を以下にまとめます。</p>
<hr />
<h2>🧩 必要最低限の拡張機能（Extensions）</h2>

拡張機能名 | 用途 | 導入方法
-- | -- | --
ControlNet | ポーズや構図制御に必須。OpenPoseやDepthでメカのポーズを制御可能。 | Web UIの「Extensions」→「Available」→「controlnet」で検索・Install。再起動後、モデルを自動DLまたは手動配置。
Civitai Helper | Civitaiからモデル・LoRAを簡単にDL・管理できる。 | 同上。「civitai-helper」で検索・Install。
Additional Networks | LoRAやLyCORISの読み込みに必要。 | 同上。「additional-networks」で検索・Install。


<hr />
<h2>📦 導入手順（簡易）</h2>
<pre><code class="language-bash"># 1. AUTOMATIC1111のインストール（初回のみ）
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
cd stable-diffusion-webui
# Python仮想環境を作成して起動（任意）
# モデルを配置して起動
</code></pre>
<pre><code class="language-bash"># 2. モデルの配置
# MechaMixなどの .safetensors ファイルを以下に配置
models/Stable-diffusion/
# LoRAは以下に配置
models/Lora/
</code></pre>
<pre><code class="language-bash"># 3. 拡張機能の導入
# Web UI起動後、Extensionsタブから必要な拡張機能を検索・Install
# 再起動後、ControlNetモデルなどを自動DLまたは手動配置
</code></pre>
<pre><code class="language-bash"># 4. テスト生成設定例
Prompt: a giant mecha robot, detailed mechanical parts, sci-fi background
Negative Prompt: (worst quality, low quality:1.4), EasyNegative, badhandv4, text, watermark
Sampler: DPM++ 2M Karras
Steps: 20
CFG: 7
Clip skip: 2
</code></pre>
<hr />
<h2>🔧 補足</h2>
<ul>
<li><strong>ControlNet</strong>のOpenPoseやDepthを併用することで、構図やポーズの制御がしやすくなります。</li>
<li><strong>SDXLモデル（Mecha XL）<strong>を使う場合は、Web UIの</strong>SDXL対応設定</strong>（VAEやClip Skip）を確認してください。</li>
</ul>
<hr />
<h3>📚 参考リンク</h3>
<ul>
<li><a href="https://github.com/AUTOMATIC1111/stable-diffusion-webui">AUTOMATIC1111 GitHub</a></li>
<li><a href="https://civitai.com/models">Civitai モデル一覧</a></li>
</ul>
<hr />
<p>次は、ControlNetのおすすめプリプロセッサ（OpenPoseやDepth）とその導入方法をまとめましょうか？</p>
<!--EndFragment --></BODY></HTML>**✅ AUTOMATIC1111でメカ画像生成をテストするための最小構成とおすすめ拡張機能・モデル一覧（GitHub Markdown形式）**

---

## ✅ 前提：ローカル環境でのテスト目的

AUTOMATIC1111 Web UIを使って、**メカ系画像の生成テスト**を行うための最小構成を以下にまとめます。

---

## 🧩 必要最低限の拡張機能（Extensions）

| 拡張機能名 | 用途 | 導入方法 |
|------------|------|----------|
| **ControlNet** | ポーズや構図制御に必須。OpenPoseやDepthでメカのポーズを制御可能。 | Web UIの「Extensions」→「Available」→「controlnet」で検索・Install。再起動後、モデルを自動DLまたは手動配置。 |
| **Civitai Helper** | Civitaiからモデル・LoRAを簡単にDL・管理できる。 | 同上。「civitai-helper」で検索・Install。 |
| **Additional Networks** | LoRAやLyCORISの読み込みに必要。 | 同上。「additional-networks」で検索・Install。 |

---

## 🧠 推奨モデル（メカ系）

### ✅ メインモデル（Checkpoint）

| モデル名 | ベース | 特徴 | ダウンロードURL |
|----------|--------|------|------------------|
| **MechaMix v1.0** | SD 1.5 | メカ特化のマージモデル。Trigger Word: `mecha` | [[MechaMix v1.0 on Civitai](https://civitai.com/models/69438/mechamix)](https://civitai.com/models/69438/mechamix) |

---

### 🔁 MechaMixの代替モデル（同じくメカ特化）

| モデル名 | タイプ | ベース | 特徴 | ダウンロードURL |
|----------|--------|--------|------|------------------|
| **MechaDream All-in-one v1** | Checkpoint | SD 1.5 | メカ＋メカ娘両対応。ControlNetとの相性良好。 | [[MechaDream All-in-one on Civitai](https://civitai.com/models/47135/mechadream-all-in-one)](https://civitai.com/models/47135/mechadream-all-in-one) |
| **Mecha - XL v1.0** | Checkpoint | SDXL 1.0 | SDXL対応のメカ特化モデル。高解像度向け。 | [[Mecha XL v1.0 on Civitai](https://civitai.com/models/145214/mecha-xl)](https://civitai.com/models/145214/mecha-xl) |
| **OriginMecha（起源）** | LoRA | SD 1.5 | 多彩なメカスタイルを追加可能。MechaMixと併用推奨。 | [[OriginMecha on Civitai](https://civitai.com/models/76693/mecha?modelVersionId=81465)](https://civitai.com/models/76693/mecha?modelVersionId=81465) |

---

## 📦 導入手順（簡易）

```bash
# 1. AUTOMATIC1111のインストール（初回のみ）
git clone https://github.com/AUTOMATIC1111/stable-diffusion-webui.git
cd stable-diffusion-webui
# Python仮想環境を作成して起動（任意）
# モデルを配置して起動
```

```bash
# 2. モデルの配置
# MechaMixなどの .safetensors ファイルを以下に配置
models/Stable-diffusion/
# LoRAは以下に配置
models/Lora/
```

```bash
# 3. 拡張機能の導入
# Web UI起動後、Extensionsタブから必要な拡張機能を検索・Install
# 再起動後、ControlNetモデルなどを自動DLまたは手動配置
```

```bash
# 4. テスト生成設定例
Prompt: a giant mecha robot, detailed mechanical parts, sci-fi background
Negative Prompt: (worst quality, low quality:1.4), EasyNegative, badhandv4, text, watermark
Sampler: DPM++ 2M Karras
Steps: 20
CFG: 7
Clip skip: 2
```

---

## 🔧 補足

- **ControlNet**のOpenPoseやDepthを併用することで、構図やポーズの制御がしやすくなります。
- **SDXLモデル（Mecha XL）**を使う場合は、Web UIの**SDXL対応設定**（VAEやClip Skip）を確認してください。

---

### 📚 参考リンク

- [[AUTOMATIC1111 GitHub](https://github.com/AUTOMATIC1111/stable-diffusion-webui)](https://github.com/AUTOMATIC1111/stable-diffusion-webui)
- [[Civitai モデル一覧](https://civitai.com/models)](https://civitai.com/models)

---

次は、ControlNetのおすすめプリプロセッサ（OpenPoseやDepth）とその導入方法をまとめましょうか？