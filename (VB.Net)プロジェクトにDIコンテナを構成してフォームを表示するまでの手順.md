2025/05/21 記載  
環境: Windows 11  
VB.NET 2022  
Framework: Net9.0  

# 目的  
* VB.Net でDIコンテナ実装手順の確立
* Net9 環境でプロジェクト構築手順の確立
* Net9 環境でNlog実装手順の確立
* Net9 環境で `appsettings.json` 使用方法の確立
* VB.Net でテストプロジェクト作成手順の確立

# 手順  
1.  NuGetパッケージの追加
2.  `Sub Main()` メソッドを実装した `Program.vb` スタートアップオブジェクトファイルの作成
3. プロジェクトファイル `～.vbproj` の修正
4. プロジェクトのスタートアップ を `Sub Main()` へ変更
5. `appsettings.json` の作成
6. CustomSettingクラス の作成
7. Form1へのDIコンテナ実装
8. Form1へのLogger(Nlog)実装
9. Form2へのDIコンテナ実装
10. Form2へのLogger(Nlog)実装
11. テストプロジェクトの作成
12. 単体テストロジックの作成
13. 単体テストの実施