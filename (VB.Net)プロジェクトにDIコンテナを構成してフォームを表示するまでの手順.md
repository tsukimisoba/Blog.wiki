2025/05/21 記載  
環境: Windows 11  
VB.NET 2022  
Framework: Net9.0  

# プロジェクトにDIコンテナを構成してフォームを表示するまでの手順
## 目的  
* VB.Net でDIコンテナ実装手順の確立
* Net9 環境でプロジェクト構築手順の確立
* Net9 環境でNlog実装手順の確立
* Net9 環境で `appsettings.json` 使用方法の確立
* VB.Net でテストプロジェクト作成手順の確立

---

## 構成図
```
/myapp
├── /Controllers      # コントローラー（リクエスト処理）※今回無
├── /Models           # モデル（データ管理）
│   └── CustomSettings.vb
├── /Views            # ビュー（UI表示）
│   ├── Form1.vb
│   └── Form2.vb
├── /Services         # ビジネスロジック（サービス層）※今回無
├── /Config           # 設定ファイル（環境設定など）
│   └── appsettings.json
└── Program.vb        # アプリケーションのエントリーポイント
```

## 手順  
1.  NuGetパッケージの追加
2.  `Sub Main()` メソッドを実装した `Program.vb` スタートアップオブジェクトファイルの作成
3. プロジェクトファイル `～.vbproj` の修正
4. プロジェクトのスタートアップ を `Sub Main()` へ変更
5. `appsettings.json` の作成
6. CustomSettingクラス の作成
7. Form1への実装
8. Form2への実装
9. テストプロジェクトの作成
10. 単体テストロジックの作成
11. 単体テストの実施

---

## 手順詳細
### 手順1. NuGetパッケージの追加
必要なパッケージをインストールします。  
```sh
dotnet add package Microsoft.Extensions.Configuration
dotnet add package Microsoft.Extensions.Configuration.Xml
dotnet add package Microsoft.Extensions.Configuration.Json
dotnet add package Microsoft.Extensions.DependencyInjection
dotnet add package NLog.Extensions.Logging
```

---

### 手順2.  `Sub Main()` メソッドを実装した `Program.vb` スタートアップオブジェクトファイルの作成
```vb.net
Imports System.IO
Imports Microsoft.Extensions.Configuration
Imports Microsoft.Extensions.DependencyInjection
Imports NLog.Extensions.Logging
Imports NLog.Targets
Module Program
    Sub Main()
        ' DIコンテナの作成
        Dim services As New ServiceCollection()

        ' == 設定ファイルの読み込み ==
        Dim configBuilder As New ConfigurationBuilder()
        configBuilder.SetBasePath(Directory.GetCurrentDirectory())
        configBuilder.AddJsonFile("appsettings.json", optional:=True, reloadOnChange:=True)
        Dim configuration As IConfiguration = configBuilder.Build()
        ' == 設定ファイルの読み込みここまで ==

        ' == NLogの設定 ==
        ' 設定データをModelにマッピング
        Dim customSettings As New CustomSettings() With {
            .NlogFilePath = configuration.GetValue(Of String)("CustomSettings:NlogFilePath"),
            .NlogLevel = configuration.GetValue(Of String)("CustomSettings:NlogLevel"),
            .NlogLayout = configuration.GetValue(Of String)("CustomSettings:NlogLayout")
        }

        Dim nlogconfig As New NLog.Config.LoggingConfiguration()
        ' ファイル出力の設定
        Dim fileTarget As New FileTarget("logfile") With {
            .FileName = customSettings.NlogFilePath,
            .Layout = customSettings.NlogLayout
        }

        ' ルールの追加
        nlogconfig.AddRule(NLog.LogLevel.Info, NLog.LogLevel.Fatal, fileTarget)
        services.AddLogging(Sub(builder)
                                builder.AddNLog(nlogconfig)
                            End Sub)
        ' == NLogの設定ここまで ==

        ' == DIコンテナの設定 ==
        ' DIコンテナに登録
        services.AddSingleton(customSettings)
        ' フォームの登録
        services.AddTransient(Of Form1)()
        services.AddTransient(Of Form2)()
        ' == DIコンテナの設定ここまで ==
        ' サービスプロバイダの作成
        Dim provider As IServiceProvider = services.BuildServiceProvider()

        ' フォームの起動
        Application.Run(provider.GetService(Of Form1)())
    End Sub

End Module
```

---

### 手順3. プロジェクトファイル `～.vbproj` の修正
以下を参照  
[VB.NETでスタートアップを Main() にする方法](https://github.com/tsukimisoba/Blog/wiki/(VB.Net)VB.NET%E3%81%A7%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%82%92-Main()-%E3%81%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95#vbnet%E3%81%A7%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%82%92-main-%E3%81%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)

---

### 手順4. プロジェクトのスタートアップ を `Sub Main()` へ変更
以下を参照  
[VB.NETでスタートアップを Main() にする方法](https://github.com/tsukimisoba/Blog/wiki/(VB.Net)VB.NET%E3%81%A7%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%82%92-Main()-%E3%81%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95#vbnet%E3%81%A7%E3%82%B9%E3%82%BF%E3%83%BC%E3%83%88%E3%82%A2%E3%83%83%E3%83%97%E3%82%92-main-%E3%81%AB%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)

---

### 手順5. `appsettings.json` の作成
```json
{
  "CustomSettings": {
    "NlogFilePath": "W:\\Nlog\\Applog_${shortdate}.log",
    "NlogLevel": "Info",
    "NlogLayout": "${longdate}|${level:uppercase=true}|${message}"
  }
}
```

---

### 手順6. CustomSettingクラス の作成

```vb.net
Public Class CustomSettings
    Public Property NlogFilePath As String
    Public Property NlogLevel As String
    Public Property NlogLayout As String
End Class
```

---

### 手順7. Form1へのDIコンテナ実装

```vb.net
Imports Microsoft.Extensions.Logging
Imports Microsoft.Extensions.DependencyInjection
Public Class Form1
    Private ReadOnly _logger As ILogger(Of Form1)
    Private ReadOnly _provider As IServiceProvider
    Private WithEvents btnToForm2 As New Button()

    ' DIコンテナからILoggerを受け取る
    ' DIコンテナから IServiceProvider を受け取る
    Public Sub New(logger As ILogger(Of Form1),
                   provider As IServiceProvider)
        InitializeComponent()
        _provider = provider
        _logger = logger
        _logger.LogInformation("Form1が初期化されました。")

        ' 「Form2へ」ボタンの設定
        btnToForm2.Text = "Form2へ"
        btnToForm2.Size = New Size(100, 30)
        btnToForm2.Location = New Point(50, 50)
        Me.Controls.Add(btnToForm2)
    End Sub

    Public Function TestAdd(a As Integer, b As Integer) As Integer
        Return a + b
    End Function

    ' ExportInfoLogメソッド: 指定された文字列をログ出力
    Public Sub ExportInfoLog(ByVal message As String)
        _logger.LogInformation($"ログ出力: {message}")
    End Sub

    ' 「Form2へ」ボタンのクリックイベント
    Private Sub btnToForm2_Click(sender As Object, e As EventArgs) Handles btnToForm2.Click
        Dim form2 As Form2 = _provider.GetService(Of Form2)()
        form2.Show()
        Me.Hide() ' Form1 を非表示にする
    End Sub
End Class
```

---

### 手順8. Form2への実装
```vb.net
Imports Microsoft.Extensions.Logging
Imports Microsoft.Extensions.DependencyInjection
Public Class Form2
    Private ReadOnly _logger As ILogger(Of Form2)
    Private ReadOnly _provider As IServiceProvider
    Private WithEvents btnBack As New Button()

    ' DIコンテナから IServiceProvider を受け取る
    Public Sub New(logger As ILogger(Of Form2),
                   provider As IServiceProvider)
        InitializeComponent()
        _provider = provider

        ' 「戻る」ボタンの設定
        btnBack.Text = "戻る"
        btnBack.Size = New Size(100, 30)
        btnBack.Location = New Point(50, 50)
        Me.Controls.Add(btnBack)
    End Sub

    ' 「戻る」ボタンのクリックイベント
    Private Sub btnBack_Click(sender As Object, e As EventArgs) Handles btnBack.Click
        Dim form1 As Form1 = _provider.GetService(Of Form1)()
        form1.Show()
        Me.Hide() ' Form2 を非表示にする
    End Sub
End Class
```

---
