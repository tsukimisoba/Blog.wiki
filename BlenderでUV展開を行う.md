<html>
<body>
<!--StartFragment--><html><head></head><body><p>Blenderでモデルを作成し、UV展開を行う際に<strong>スケール適用（Ctrl+A）を含めた正しい手順</strong>を踏むことで、UVの歪みや不整合を防げます。以下に、<strong>UV展開なしのモデルのロードから展開・スケール適用までの一連の操作</strong>を、詳細に箇条書きで整理しました。</p>
<hr>
<h2>🧭 BlenderでUV展開前の準備と操作手順</h2>
<h3>① モデルのロード（UV展開なし）</h3>
<ul>
<li>Blenderを起動</li>
<li><code>Shift + A</code> → 「Mesh」から任意のプリミティブ（Cube, Sphereなど）を追加</li>
<li>もしくは、外部から <code>.obj</code> や <code>.fbx</code> ファイルをインポート（<code>File &gt; Import</code>）</li>
</ul>
<h3>② スケールの確認と適用（UV展開前に必須）</h3>
<ul>
<li><strong>オブジェクトモード</strong>でモデルを選択</li>
<li><code>Nキー</code> → 「Item」タブで「Scale」がすべて <code>1.000</code> であるか確認</li>
<li>拡大・縮小していた場合：
<ul>
<li><code>Ctrl + A</code> → 「Scale」を選択（これでスケールがリセットされ、UV展開時の歪みを防止）</li>
</ul></li>
</ul>
<blockquote>
<p>💡 スケールが適用されていないと、UVマップが実際の形状とズレてしまうことがあります</p>
</blockquote>
<hr>
<h2>🎨 UV展開のオペレーション手順</h2>
<h3>③ 編集モードに切り替え</h3>
<ul>
<li>モデルを選択 → <code>Tabキー</code> → 「Edit Mode」</li>
</ul>
<h3>④ 展開対象の面を選択</h3>
<ul>
<li><code>Aキー</code>で全選択（もしくは部分選択）</li>
</ul>
<h3>⑤ シームの設定（必要に応じて）</h3>
<ul>
<li>展開の境界線を指定する場合：
<ul>
<li>エッジを選択 → <code>Ctrl + E</code> → 「Mark Seam」</li>
<li>例：立方体なら角をシームにすると展開がきれい</li>
</ul></li>
</ul>
<h3>⑥ UV展開の実行</h3>
<ul>
<li><code>Uキー</code> → 以下のいずれかを選択：
<ul>
<li><strong>Smart UV Project</strong>（自動展開・初心者向け）</li>
<li><strong>Unwrap</strong>（シームを使った展開）</li>
<li><strong>Cube Projection / Project from View</strong>（形状や用途に応じて）</li>
</ul></li>
</ul>
<h3>⑦ UVマップの確認と調整</h3>
<ul>
<li><code>UV Editor</code>ウィンドウを開く（画面分割して表示）</li>
<li>展開されたUVを確認し、必要に応じて手動で移動・スケール調整</li>
</ul>
<hr>
<h2>✅ 最終チェックポイント</h2>

項目 | 内容
-- | --
スケール適用済みか？ | Ctrl + A → Scale を実行
UV展開方法は適切か？ | モデル形状に合った展開方式を選択
UVマップが歪んでいないか？ | UV Editorで確認・調整
Unityで使う予定なら？ | UVが1枚に収まるようにパッキング推奨（Pack Islands）


<hr>
<p>UnityとBlenderを連携させる場合、<strong>UV展開の精度がテクスチャの見栄えに直結</strong>します。もし文太くんの羽根や模様をリアルに再現したいなら、シームの工夫やテクスチャの解像度も重要になりますよ。</p>
<p>必要なら、具体的なモデル例やUV展開のベストプラクティスも一緒に見ていきましょう。どんな形状で試してみたいですか？</p>
</body></html><!--EndFragment-->
</body>
</html>