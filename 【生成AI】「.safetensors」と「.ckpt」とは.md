<HTML><HEAD></HEAD><BODY><!--StartFragment --><p><strong>「.safetensors」と「.ckpt」は、Stable DiffusionなどのAI画像生成モデルを保存・読み込みするためのファイル形式です。どちらも学習済みモデルの中身（重みや構造）を保持していますが、目的や安全性に違いがあります。</strong></p>
<hr />
<h2>🧠 .ckpt（Checkpoint）とは？</h2>
<ul>
<li><strong>PyTorchの標準形式</strong>で、モデルの重みや構成を保存するファイル。</li>
<li>拡張子は <code>.ckpt</code>（checkpointの略）。</li>
<li><strong>pickle形式</strong>で保存されており、柔軟性が高い反面、以下のようなリスクがあります：</li>
</ul>
<h3>🔻 デメリット</h3>
<ul>
<li><strong>セキュリティリスク</strong>：pickle形式は、読み込み時に<strong>任意のPythonコードが実行される可能性</strong>があり、悪意あるコードが仕込まれることも。</li>
<li><strong>読み込みが遅い</strong>：モデルサイズが大きいと、起動時に時間がかかる。</li>
<li><strong>互換性が限定的</strong>：PyTorch以外の環境では扱いにくい。</li>
</ul>
<hr />
<h2>🛡️ .safetensors とは？</h2>
<ul>
<li><strong>Hugging Face社が開発した新しい安全なモデル保存形式</strong>。</li>
<li>拡張子は <code>.safetensors</code>。</li>
<li>pickleを使わず、<strong>純粋なテンソルデータのみを保存</strong>するため、以下の利点があります：</li>
</ul>
<h3>✅ メリット</h3>
<ul>
<li><strong>安全性が高い</strong>：コード実行が含まれないため、<strong>悪意あるコードの混入を防止</strong>。</li>
<li><strong>高速読み込み</strong>：従来形式よりも<strong>最大100倍高速</strong>に読み込めるケースも。</li>
<li><strong>メモリ効率が良い</strong>：必要な部分だけを読み込めるため、<strong>VRAMの節約にも有利</strong>。</li>
<li><strong>主要フレームワークと互換</strong>：PyTorch、TensorFlow、JAXなどで利用可能。</li>
</ul>
<hr />
<h2>🧩 どちらを選ぶべき？</h2>

比較項目 | .ckpt | .safetensors
-- | -- | --
安全性 | ⚠️ 低（pickle依存） | ✅ 高（コード実行なし）
読み込み速度 | ⏳ 遅め | ⚡ 高速
メモリ効率 | ❌ 全体読み込み | ✅ 部分読み込み可能
推奨度 | 古いモデルで使用 | 新規導入はsafetensors推奨


<p>Stable Diffusion Web UI（AUTOMATIC1111）でも、<strong>safetensors形式のモデルが推奨</strong>されています。</p>
<hr />
<h2>🧪 変換も可能</h2>
<p>もし <code>.ckpt</code> 形式しかない場合でも、以下のように変換できます：</p>
<pre><code class="language-python">import torch
from safetensors.torch import save_file

model = torch.load(&quot;model.ckpt&quot;)
save_file(model, &quot;model.safetensors&quot;)
</code></pre>
<hr />
<p>次は、メカ系におすすめの <code>.safetensors</code> モデルや、配置フォルダの構成もご案内できます。モデル選びで迷っていたら、用途を教えてください。おすすめを絞り込めますよ。</p>
<p><strong>参考</strong>：<br />
<a href="https://romptn.com/article/8106">romptn.comの解説</a><br />
<a href="https://qiita.com/yonaka15/items/e738a33cbbac1ddc0402">Qiitaの技術記事</a></p>
<!--EndFragment --></BODY></HTML>**「.safetensors」と「.ckpt」は、Stable DiffusionなどのAI画像生成モデルを保存・読み込みするためのファイル形式です。どちらも学習済みモデルの中身（重みや構造）を保持していますが、目的や安全性に違いがあります。**

---

## 🧠 .ckpt（Checkpoint）とは？

- **PyTorchの標準形式**で、モデルの重みや構成を保存するファイル。
- 拡張子は `.ckpt`（checkpointの略）。
- **pickle形式**で保存されており、柔軟性が高い反面、以下のようなリスクがあります：

### 🔻 デメリット
- **セキュリティリスク**：pickle形式は、読み込み時に**任意のPythonコードが実行される可能性**があり、悪意あるコードが仕込まれることも。
- **読み込みが遅い**：モデルサイズが大きいと、起動時に時間がかかる。
- **互換性が限定的**：PyTorch以外の環境では扱いにくい。

---

## 🛡️ .safetensors とは？

- **Hugging Face社が開発した新しい安全なモデル保存形式**。
- 拡張子は `.safetensors`。
- pickleを使わず、**純粋なテンソルデータのみを保存**するため、以下の利点があります：

### ✅ メリット
- **安全性が高い**：コード実行が含まれないため、**悪意あるコードの混入を防止**。
- **高速読み込み**：従来形式よりも**最大100倍高速**に読み込めるケースも。
- **メモリ効率が良い**：必要な部分だけを読み込めるため、**VRAMの節約にも有利**。
- **主要フレームワークと互換**：PyTorch、TensorFlow、JAXなどで利用可能。

---

## 🧩 どちらを選ぶべき？

| 比較項目 | .ckpt | .safetensors |
|----------|-------|---------------|
| 安全性 | ⚠️ 低（pickle依存） | ✅ 高（コード実行なし） |
| 読み込み速度 | ⏳ 遅め | ⚡ 高速 |
| メモリ効率 | ❌ 全体読み込み | ✅ 部分読み込み可能 |
| 推奨度 | 古いモデルで使用 | **新規導入はsafetensors推奨** |

Stable Diffusion Web UI（AUTOMATIC1111）でも、**safetensors形式のモデルが推奨**されています。

---

## 🧪 変換も可能

もし `.ckpt` 形式しかない場合でも、以下のように変換できます：

```python
import torch
from safetensors.torch import save_file

model = torch.load("model.ckpt")
save_file(model, "model.safetensors")
```

---

次は、メカ系におすすめの `.safetensors` モデルや、配置フォルダの構成もご案内できます。モデル選びで迷っていたら、用途を教えてください。おすすめを絞り込めますよ。  

**参考**：  
[[romptn.comの解説](https://romptn.com/article/8106)](https://romptn.com/article/8106)  
[[Qiitaの技術記事](https://qiita.com/yonaka15/items/e738a33cbbac1ddc0402)](https://qiita.com/yonaka15/items/e738a33cbbac1ddc0402)