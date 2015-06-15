## 運用方法

本リポジトリは GitHub Flow を採用する

### branch
* master : メインブランチ
* feature branch : トピックブランチで、派生元は master とする 

### issue
* 仕様・要件が確定したものから登録
* バグ報告
* 詳細はコメントにて記載
* ラベル : 
	
### 作業手順
1. 各自ローカルリポジトリの master にチェックアウト
2. `git pull` （新たに作業用ブランチを切る前に必ずリポジトリを最新化すること）
3. `git checkout -b <new branch name>` (作業ブランチの派生元は必ず master とする)
4. `git add <file name>` or `git add -A`
5. `git commit -m “commit message”`
6. `git push`
7. プルリクエスト作成、マージ

#### ブランチ名の付け方

/* 後で追記 */

#### コミットと issue の紐付け
* 1つの issue に対して切るブランチは1つ
* issue がクローズまたは master にマージ後はそのブランチでは作業しない

コミットメッセージにはそのコミットがどの issue の対応をしていたのかが分かるようにするため、 issue 番号を付与し、作業内容を簡潔に記述すること	

	例1 : $ git commit -m “set variables at _config.scss #12”

issue 番号(#12)をクリックすると該当する issue を参照することができる

### プルリクエストについて
#### 手順（後に作成）

## 参考

### GitHub Flow
* [https://gist.github.com/Gab-km/3705015](https://gist.github.com/Gab-km/3705015) (※ 翻訳版)
* [http://scottchacon.com/2011/08/31/github-flow.html](http://scottchacon.com/2011/08/31/github-flow.html) (※ 元記事)

### git flow
* [いまさら聞けない、成功するブランチモデルとgit-flowの基礎知識 (1/2)](http://www.atmarkit.co.jp/ait/articles/1311/18/news017.html)
* [A successful Git branching model](http://nvie.com/posts/a-successful-git-branching-model/) (元記事)
* [A successful Git branching model を翻訳しました](http://keijinsonyaban.blogspot.jp/2010/10/successful-git-branching-model.html)

### デプロイメント
* [WordPress サイト制作におけるデプロイメントを考える 〜 Git とデプロイメントサービスの活用〜](http://www.slideshare.net/torumiki/20140607-wpkansai-wordpressdeployment)