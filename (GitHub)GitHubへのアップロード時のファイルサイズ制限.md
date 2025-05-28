2025/05/28 記載  
GitHubのファイルサイズ制限は以下の通りです：

- **個々のファイル**: 最大 **100MB**（これを超えるとGitHubへのプッシュが拒否されます）
- **リポジトリ全体**: 推奨は **1GB未満**、最大 **5GB**（これを超えるとGitHubのサポートから警告が来る可能性があります）
- **ブラウザ経由でアップロード**: 最大 **25MB**
- **Git Large File Storage (Git LFS)** を使用すると、100MB以上のファイルも管理可能

大きなファイルを扱う場合は、Git LFSの導入を検討すると良いですね。詳しくは[こちら](https://docs.github.com/ja/repositories/working-with-files/managing-large-files/about-large-files-on-github)をチェックしてみてください。