<HTML><HEAD></HEAD><BODY><!--StartFragment --><p><strong>Civitaiから .safetensors または .ckpt モデルをダウンロードするには、モデルページで形式を確認し、Downloadボタンから取得します。基本的にアカウント不要で無料です。</strong></p>
<hr />
<h2>🧭 Civitaiでのモデルダウンロード手順（2025年最新版）</h2>
<h3>① Civitai公式サイトへアクセス</h3>
<ul>
<li>URL：<a href="https://civitai.com">https://civitai.com</a></li>
<li>アカウント登録は任意（お気に入り保存やコメント投稿には必要）</li>
</ul>
<hr />
<h3>② モデルを検索する</h3>
<ul>
<li>上部の検索バーにキーワードを入力（例：「mecha」「anime」「realistic」など）</li>
<li>タグやフィルターで絞り込みも可能：
<ul>
<li>モデルタイプ：Checkpoint（.ckpt/.safetensors）、LoRA、VAE、ControlNetなど</li>
<li>評価順・ダウンロード数順で並び替え可能</li>
</ul>
</li>
</ul>
<hr />
<h3>③ モデルページを開く</h3>
<ul>
<li>気になるモデルをクリックすると詳細ページが表示されます</li>
<li>ページ内で以下を確認：</li>
</ul>

項目 | 内容
-- | --
ファイル形式 | .safetensors が推奨。.ckpt は旧形式で注意が必要
モデルサイズ | 数百MB〜数GB。VRAMに応じて選択
ライセンス | 商用利用可否、改変可否などを確認（CreativeMLなど）
推奨設定 | VAE、プロンプト例、推奨解像度などが記載されていることも


<hr />
<h3>④ ダウンロード方法</h3>
<ul>
<li>モデルページ右上または下部に「Download」ボタンがあります</li>
<li>複数ファイルがある場合は、形式ごとに表示されます：</li>
</ul>
<pre><code class="language-text">✅ realisticVision_v5.safetensors (recommended)
❌ realisticVision_v5.ckpt (deprecated)
</code></pre>
<ul>
<li><code>.safetensors</code> を選んでクリック → ダウンロード開始</li>
</ul>
<hr />
<h3>⑤ ファイルの配置</h3>
<p>ダウンロードしたモデルは以下のフォルダに配置します：</p>
<pre><code class="language-plaintext">stable-diffusion-webui\models\Stable-diffusion\
</code></pre>
<p>※ファイル名は自由ですが、わかりやすくしておくとUI上で選択しやすくなります。</p>
<hr />
<h2>🛡️ 安全性の注意点</h2>
<ul>
<li><code>.ckpt</code> 形式は <strong>pickleベースでコード実行のリスクがある</strong>ため、<strong>警告が出るモデルは避けるのが安全</strong>です</li>
<li><code>.safetensors</code> 形式は <strong>高速・安全・メモリ効率が良い</strong>ため、現在の主流です</li>
</ul>
<hr />
<h2>🔍 参考情報</h2>
<ul>
<li><a href="https://sakasaai.com/civitaiguide/">SAKASA AIのCivitai使い方ガイド</a></li>
<li><a href="https://fullfront.co.jp/blog/generative-ai/image-generation/civitai-ai-model-download-guide/">FullFrontのCivitai活用法</a></li>
<li><a href="https://ai.sakuru-games.com/how-to-download-checkpoint-from-civitai/">サクッと生成AI：Checkpointのダウンロード手順</a></li>
<li><a href="https://romptn.com/article/8106">romptn：safetensorsとは？</a></li>
<li><a href="https://note.com/aisola/n/n3773393e7cc9">note：警告モデルの危険性</a></li>
</ul>
<hr />
<p>次は、メカ系やリアル系でおすすめのモデルを用途別にご紹介できます。生成したい画像のジャンルを教えていただければ、最適なモデルを提案できますよ。</p>
<!--EndFragment --></BODY></HTML>**Civitaiから .safetensors または .ckpt モデルをダウンロードするには、モデルページで形式を確認し、Downloadボタンから取得します。基本的にアカウント不要で無料です。**

---

## 🧭 Civitaiでのモデルダウンロード手順（2025年最新版）

### ① Civitai公式サイトへアクセス
- URL：[https://civitai.com/](https://civitai.com)
- アカウント登録は任意（お気に入り保存やコメント投稿には必要）

---

### ② モデルを検索する

- 上部の検索バーにキーワードを入力（例：「mecha」「anime」「realistic」など）
- タグやフィルターで絞り込みも可能：
  - モデルタイプ：Checkpoint（.ckpt/.safetensors）、LoRA、VAE、ControlNetなど
  - 評価順・ダウンロード数順で並び替え可能

---

### ③ モデルページを開く

- 気になるモデルをクリックすると詳細ページが表示されます
- ページ内で以下を確認：

| 項目 | 内容 |
|------|------|
| ファイル形式 | `.safetensors` が推奨。`.ckpt` は旧形式で注意が必要 |
| モデルサイズ | 数百MB〜数GB。VRAMに応じて選択 |
| ライセンス | 商用利用可否、改変可否などを確認（CreativeMLなど） |
| 推奨設定 | VAE、プロンプト例、推奨解像度などが記載されていることも

---

### ④ ダウンロード方法

- モデルページ右上または下部に「Download」ボタンがあります
- 複数ファイルがある場合は、形式ごとに表示されます：

```text
✅ realisticVision_v5.safetensors (recommended)
❌ realisticVision_v5.ckpt (deprecated)
```

- `.safetensors` を選んでクリック → ダウンロード開始

---

### ⑤ ファイルの配置

ダウンロードしたモデルは以下のフォルダに配置します：

```plaintext
stable-diffusion-webui\models\Stable-diffusion\
```

※ファイル名は自由ですが、わかりやすくしておくとUI上で選択しやすくなります。

---

## 🛡️ 安全性の注意点

- `.ckpt` 形式は **pickleベースでコード実行のリスクがある**ため、**警告が出るモデルは避けるのが安全**です
- `.safetensors` 形式は **高速・安全・メモリ効率が良い**ため、現在の主流です

---

## 🔍 参考情報

- [[SAKASA AIのCivitai使い方ガイド](https://sakasaai.com/civitaiguide/)](https://sakasaai.com/civitaiguide/)
- [[FullFrontのCivitai活用法](https://fullfront.co.jp/blog/generative-ai/image-generation/civitai-ai-model-download-guide/)](https://fullfront.co.jp/blog/generative-ai/image-generation/civitai-ai-model-download-guide/)
- [[サクッと生成AI：Checkpointのダウンロード手順](https://ai.sakuru-games.com/how-to-download-checkpoint-from-civitai/)](https://ai.sakuru-games.com/how-to-download-checkpoint-from-civitai/)
- [[romptn：safetensorsとは？](https://romptn.com/article/8106)](https://romptn.com/article/8106)
- [[note：警告モデルの危険性](https://note.com/aisola/n/n3773393e7cc9)](https://note.com/aisola/n/n3773393e7cc9)

---

次は、メカ系やリアル系でおすすめのモデルを用途別にご紹介できます。生成したい画像のジャンルを教えていただければ、最適なモデルを提案できますよ。