2025/05/21 記載
# VB.NETでスタートアップを `Main()` にする方法

### <注意点>
- **Visual Studio 17.3.0以降**では、プロジェクトのプロパティメニューが変更され、`Main()`をスタートアップオブジェクトに指定できない場合があります。
- **解決策**: `.vbproj`を手動で編集します(後述 手順 7. 以降を実施)。

---

## スタートアップを`Main()`に変更する手順
### 目的: Visual Studioの設定を変更して、 `Main()` をスタートアップとして指定できるようにします。
### **手順( `Sub Main` が表示される場合)**
1. ** `Sub Main` の作成
2. **ソリューションエクスプローラー**でプロジェクトを選択
3. **[プロジェクト]メニュー** → **[プロパティ]** をクリック
4. **[アプリケーション]タブ**を開く
5. **[アプリケーションフレームワークを有効にする]** のチェックを外す
6. **[スタートアップオブジェクト]** を `Sub Main` に変更
  
### ( **上記手順で `Sub Main` が表示されない場合)**
7. ** `.vbproj` ファイル** の設定確認/変更
8. **再度プロジェクトの [スタートアップオブジェクト]** を `Sub Main` に変更

---

## **1. `Sub Main()` メソッドの作成**
コード例(1)  
`Main()` メソッドを作成し、アプリケーションのエントリポイントとして設定します。
```vb.net
Module Program
    Sub Main()
        ' フォームを起動
        Application.Run(New MainForm())
    End Sub
End Module
```

コード例(2)    
`Main()` でコマンドライン引数を受け取る場合は、以下のように定義します。

```vb.net
Module Program
    Sub Main(args() As String)
        If args.Length > 0 Then
            Console.WriteLine("引数: " & String.Join(", ", args))
        End If
        ' フォームを起動
        Application.Run(New MainForm())
    End Sub
End Module
```
**ポイント:**
- `args()` を使うことで、コマンドライン引数を処理できる。

---

## **2. スタートアップオブジェクトの設定**
Visual Studioのプロジェクト設定で、**スタートアップオブジェクト**を`Sub Main`に変更します。

---

## **3. [プロジェクト]メニュー** → **[プロパティ]** をクリック

---

## **4. [アプリケーション]タブ**を開く

---

## **5. [アプリケーションフレームワークを有効にする]** のチェックを外す

---

## **6. [スタートアップオブジェクト]** を `Sub Main` に変更

---

## **7. `.vbproj` ファイルの設定を確認/修正**
プロジェクトの `.vbproj`ファイルを開き、以下の設定か確認します。  
設定が相違している場合は修正または追記します。  

```xml
<PropertyGroup>
    <MyType>WindowsFormsWithCustomSubMain</MyType>
    <StartupObject>Program</StartupObject>
</PropertyGroup>
```
**ポイント:**
- `StartupObject` に `Program` を指定することで、`Main()`メソッドをエントリポイントとして認識させる。

---

8. **再度プロジェクトの [スタートアップオブジェクト]** を `Sub Main` に変更

---

この方法で、VB.NETの`Main()`プロシージャーをクラスで定義できます  
詳細な情報は[こちら](https://learn.microsoft.com/ja-jp/dotnet/visual-basic/programming-guide/program-structure/main-procedure#requirements-for-the-main-procedure)も参考にしてください。  
