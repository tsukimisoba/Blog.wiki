<HTML><HEAD></HEAD><BODY><!--StartFragment --><p>薫さん、AUTOMATIC1111版 Stable Diffusion Web UI が起動して <code>http://127.0.0.1:7860</code> にアクセスできているということは、<strong>基本的な導入は完了しています</strong>。ここからは「次の導入手順」として、<strong>モデルの選択・拡張機能の導入・設定の最適化</strong>などを進めていく段階です。</p>
<hr />
<h2>🧱 ステップ1：モデルの導入（.safetensors / .ckpt）</h2>
<h3>✅ モデルファイルの配置</h3>
<ol>
<li>Civitaiなどから <code>.safetensors</code> または <code>.ckpt</code> 形式のモデルをダウンロード</li>
<li>以下のフォルダに配置：</li>
</ol>
<pre><code>stable-diffusion-webui\models\Stable-diffusion\
</code></pre>
<h3>🔍 モデル選びのポイント</h3>

用途 | おすすめモデル例
-- | --
リアル系 | RealisticVision, Deliberate
アニメ系 | Anything V5, Counterfeit
メカ・SF系 | MechaMix, CyberRealistic


<hr />
<p>次は、<strong>おすすめプロンプト構成例</strong>や、**ControlNetの使い方（ポーズ制御）**もご案内できます。生成したい画像ジャンルがあれば、それに合わせて最適な設定をご提案できますよ。</p>
<!--EndFragment --></BODY></HTML>