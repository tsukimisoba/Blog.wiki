<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <title>CPU性能比較一覧</title>
  <style>
    body { font-family: Arial, sans-serif; line-height: 1.6; background: #f9f9f9; padding: 20px; }
    table { border-collapse: collapse; width: 100%; margin-bottom: 30px; }
    th, td { border: 1px solid #ccc; padding: 8px; text-align: center; }
    th { background-color: #eee; }
    h2 { color: #333; }
    .highlight { background-color: #dff0d8; font-weight: bold; }
  </style>
</head>
<body>

<h2>🧠 基本スペック比較</h2>
<table>
  <tr>
    <th>項目</th>
    <th>i5-14500</th>
    <th>Ryzen 7 5700X</th>
    <th>i7-14400F</th>
    <th>i7-9700K</th>
  </tr>
  <tr>
    <td>コア / スレッド</td>
    <td>14C / 20T</td>
    <td>8C / 16T</td>
    <td>16C / 24T</td>
    <td>8C / 8T</td>
  </tr>
  <tr>
    <td>最大クロック</td>
    <td>5.0 GHz</td>
    <td>4.6 GHz</td>
    <td>5.1 GHz</td>
    <td>4.9 GHz</td>
  </tr>
  <tr>
    <td>L3キャッシュ</td>
    <td>24MB</td>
    <td>32MB</td>
    <td>33MB</td>
    <td>12MB</td>
  </tr>
  <tr>
    <td>TDP</td>
    <td>65W</td>
    <td>65W</td>
    <td>65W</td>
    <td>95W</td>
  </tr>
  <tr>
    <td>メモリ対応</td>
    <td>DDR4/DDR5</td>
    <td>DDR4</td>
    <td>DDR4/DDR5</td>
    <td>DDR4</td>
  </tr>
</table>

<h2>🔬 ベンチマーク比較（参考値）</h2>
<table>
  <tr>
    <th>ベンチマーク</th>
    <th>i5-14500</th>
    <th>Ryzen 7 5700X</th>
    <th>i7-14400F</th>
    <th>i7-9700K</th>
  </tr>
  <tr>
    <td>Cinebench R23（SC）</td>
    <td>1934</td>
    <td>1531</td>
    <td>1773</td>
    <td>1279</td>
  </tr>
  <tr>
    <td>Cinebench R23（MC）</td>
    <td>21949</td>
    <td>14309</td>
    <td>24000+</td>
    <td>9416</td>
  </tr>
  <tr>
    <td>Geekbench 6（SC）</td>
    <td>2667</td>
    <td>2114</td>
    <td>2557</td>
    <td>1589</td>
  </tr>
  <tr>
    <td>Geekbench 6（MC）</td>
    <td>14869</td>
    <td>10742</td>
    <td>13682</td>
    <td>7361</td>
  </tr>
  <tr>
    <td>PassMark（MC）</td>
    <td>34661</td>
    <td>26541</td>
    <td>25659</td>
    <td>14441</td>
  </tr>
</table>

<h2>📈 i7-9700Kからの性能アップ率</h2>
<table>
  <tr>
    <th>項目</th>
    <th>i5-14500</th>
    <th>Ryzen 7 5700X</th>
    <th>i7-14400F</th>
  </tr>
  <tr>
    <td>シングル性能</td>
    <td>+51%</td>
    <td>+20%</td>
    <td>+39%</td>
  </tr>
  <tr>
    <td>マルチ性能</td>
    <td>+133%</td>
    <td>+84%</td>
    <td>+155%</td>
  </tr>
  <tr>
    <td>スレッド数</td>
    <td>+150%</td>
    <td>+100%</td>
    <td>+200%</td>
  </tr>
  <tr>
    <td>消費電力</td>
    <td>-30W</td>
    <td>-30W</td>
    <td>-30W</td>
  </tr>
</table>

<h2>🏆 おすすめ（用途別）</h2>
<table>
  <tr>
    <th>用途</th>
    <th>おすすめCPU</th>
    <th>理由</th>
  </tr>
  <tr class="highlight">
    <td>安定・静音・コスパ</td>
    <td>Ryzen 7 5700X</td>
    <td>AM4環境があるなら最適。省電力で安定性◎</td>
  </tr>
  <tr class="highlight">
    <td>最新規格・将来性</td>
    <td>i5-14500</td>
    <td>DDR5・PCIe 5.0対応。内蔵GPU付きで保険にも</td>
  </tr>
  <tr class="highlight">
    <td>高性能・マルチ処理</td>
    <td>i7-14400F</td>
    <td>Blender・Unityの重作業に強いが冷却設計が必要</td>
  </tr>
  <tr>
    <td>旧世代からの乗り換え</td>
    <td>どれでも◎</td>
    <td>i7-9700Kからはどれも大幅性能アップ。用途で選択可</td>
  </tr>
</table>

</body>
</html>
