2025/05/28記載  
## GitHub Wikiに画像をアップロードして掲載する方法
### 方法1: ローカルリポジトリから画像を追加
1. **Wikiリポジトリをクローン**  
   - GitHub Wikiの右下にある「Clone this wiki locally」のURLをコピーし、以下のコマンドでクローンします。  
     ```sh
     git clone <WikiのURL>
     ```
2. **画像を追加**  
   - `images` フォルダを作成し、画像を格納します。  
     ```sh
     mkdir images
     cp ~/Desktop/sample_image.jpg images/sample_image.jpg
     ```
3. **コミット＆プッシュ**  
   - 画像を追加したら、コミットしてプッシュします。  
     ```sh
     git add images/sample_image.jpg
     git commit -m "Add sample image"
     git push origin master
     ```
4. **Wikiページに画像を追加**  
   - Wikiページの編集モードで以下の記述を追加します。  
     ```markdown
     ![](https://github.com/<user>/<repository>/wiki/images/sample_image.jpg)
     ```
   - 保存すると、Wikiページに画像が表示されます。

### 方法2: Issueを利用して画像をアップロード
1. **新しいIssueを作成**  
   - Issueのコメント欄に画像をドラッグ＆ドロップすると、画像のURLが自動生成されます。
2. **URLをコピー**  
   - 生成されたURLをコピーし、Wikiページの編集モードで以下のように記述します。  
     ```markdown
     ![](画像のURL)
     ```
3. **保存**  
   - 「Save Page」をクリックすると、Wikiページに画像が表示されます。