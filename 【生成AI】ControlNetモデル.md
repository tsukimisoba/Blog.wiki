<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>**これらのControlNetモデル（control_canny-fp16.safetensors など）は、<a href="https://huggingface.co/webui/ControlNet-modules-safetensors">Hugging Faceのwebui/ControlNet-modules-safetensors</a>から無料でダウンロードできます。**以下に具体的な手順をまとめました。</p>
<hr />
<h2>🧭 ダウンロード手順（2025年最新版）</h2>
<h3>✅ ① ダウンロード元にアクセス</h3>
<ul>
<li>URL：<a href="https://huggingface.co/webui/ControlNet-modules-safetensors">https://huggingface.co/webui/ControlNet-modules-safetensors</a></li>
</ul>
<h3>✅ ② 必要なモデルを探す</h3>
<p>ページ内に以下のファイルが並んでいます：</p>

ファイル名 | 容量 | 用途
-- | -- | --
control_canny-fp16.safetensors | 約723MB | 輪郭抽出（線画）
control_openpose-fp16.safetensors | 約1.4GB | 骨格検出（ポーズ制御）
control_depth-fp16.safetensors | 約1.1GB | 深度情報（遠近感）


<hr />
<p>次は、ControlNetの「Preprocessor」の選び方や、これらのモデルを使った具体的な生成例（プロンプト構成）もご案内できます。どのモデルから試してみましょうか？</p>
<p><strong>出典</strong>：<br />
<a href="https://huggingface.co/webui/ControlNet-modules-safetensors">Hugging Face – ControlNet modules safetensors</a></p>
<!--EndFragment --></BODY></HTML>**これらのControlNetモデル（control_canny-fp16.safetensors など）は、[[Hugging Faceのwebui/ControlNet-modules-safetensors](https://huggingface.co/webui/ControlNet-modules-safetensors)](https://huggingface.co/webui/ControlNet-modules-safetensors)から無料でダウンロードできます。**以下に具体的な手順をまとめました。

---

## 🧭 ダウンロード手順（2025年最新版）

### ✅ ① ダウンロード元にアクセス
- URL：[https://huggingface.co/webui/ControlNet-modules-safetensors](https://huggingface.co/webui/ControlNet-modules-safetensors)

### ✅ ② 必要なモデルを探す
ページ内に以下のファイルが並んでいます：

| ファイル名 | 容量 | 用途 |
|------------|------|------|
| `control_canny-fp16.safetensors` | 約723MB | 輪郭抽出（線画） |
| `control_openpose-fp16.safetensors` | 約1.4GB | 骨格検出（ポーズ制御） |
| `control_depth-fp16.safetensors` | 約1.1GB | 深度情報（遠近感） |

### ✅ ③ ダウンロード方法
- 各ファイル名の右にある「Download」ボタンをクリック
- Hugging Faceのアカウントは不要（ただしログインしていると高速）

---

## 📂 配置先フォルダ

ダウンロードした `.safetensors` ファイルは以下に配置します：

```
stable-diffusion-webui\extensions\sd-webui-controlnet\models\
```

> フォルダが存在しない場合は手動で作成してOKです。

---

## 🔧 Web UIでの確認方法

1. Web UIを再起動
2. 「ControlNet」タブを開く（txt2img または img2img 内）
3. 「Model」欄に `control_canny-fp16`, `control_openpose-fp16` などが表示されていれば成功

---

## 🧩 補足：モデルの選び方

| 目的 | モデル名 |
|------|----------|
| 線画から生成 | `control_canny-fp16` |
| ポーズ指定 | `control_openpose-fp16` |
| 背景の遠近感 | `control_depth-fp16` |

---

次は、ControlNetの「Preprocessor」の選び方や、これらのモデルを使った具体的な生成例（プロンプト構成）もご案内できます。どのモデルから試してみましょうか？  

**出典**：  
[[Hugging Face – ControlNet modules safetensors](https://huggingface.co/webui/ControlNet-modules-safetensors)](https://huggingface.co/webui/ControlNet-modules-safetensors)