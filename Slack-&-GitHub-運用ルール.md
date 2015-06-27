## Slack

### 1. チャンネル

- #general
- #gh-notifications: GitHub からの通知用
- その他、他班の人と連携する場合はチャンネル作る、かも

### 2. GitHub からの通知

`#gh-notifications` にて、以下の場合に通知が来るように設定

- issue
    - オープン / クローズ時
    - コメントがついた時
- Pull Request
    - 同上 

## GitHub

- 本リポジトリは GitHub Flow を採用する
- Git で管理するのはテーマのみ
- 以下は wct2015 内でのルールなので、本来の使い方とは違う場合もあるかも

### 1. GitHub Flow

- master のものは常にデプロイ可能
- master を派生元としてトピックブランチを切る(ブランチ名は説明的なものにする)
- トピックブランチは何度でも push できる

### 2. branch

- ブランチは上記の通り2種類
- ひとつの issue に対して切るブランチは1つ
- issue がクローズまたは master にマージ後はそのブランチでは作業しない

#### ブランチ名の付け方

    $ git checkout -b design/make-editor-style
    
    $ git checkout -b hotfix/layout-collapse-in-sidebar
    
    など

### 3. issue

* 仕様・要件が確定したものから登録
* バグ報告
* ラベル : `bug` `content` `design` `rule` `hotfix` `priorityHigh` `priorityLow` `refactor` `wontfix`

#### 記載すること

- Assignee
    - 空のまま登録することもある
- Milestone
- description
- To Do リスト(あったりなかったり)

    - [ ] wapuu
    - [ ] nobori
    - [ ] background

- 稼働時間
    - 参考程度に見てもらえれば OK
- 締め切り(Milestone 内で完結すること)
- その他連絡事項あれば記載

#### issue にコメントする時

`@username` をつけるようにする

#### isuue が完了したら

「できた!」とかでいいので一言コメントして、issue の担当者がクローズ

### 4. commit

#### コミットと issue の紐付け

コミットメッセージにはそのコミットがどの issue の対応をしていたのかが分かるようにするため、 issue 番号を付与し、作業内容を簡潔に記述すること	

	$ git commit -m “set variables in _config.scss #12”
	
### 5. push

- トピックブランチは何回でも push して OK

### 6. Pull Request

プルリクのない push は作業途中とみなすため、作業完了 or 何らかの確認が欲しい場合は必ずプルリクを出すこと

#### 作業が完了したら

リモートに push 後、Pull Request を作成

- やったこと
- 連絡事項があれば記載

#### 作業が未完了の場合

リモートに push 後、`[WIP]` をつけて Pull Request を作成

こんな感じ [https://github.com/wpe-exp/exp/pull/80](https://github.com/wpe-exp/exp/pull/80)

- やったこと
- 確認してほしいこと

を記載

### 7. master へのマージ

- 基本的に班長が行うが、わざわざ確認しなくても良い場合は担当者がマージしてもいい
- デプロイ先はあくまでテストサイトなので、何かあっても大した問題にはならない
- master へマージされたら、班長が手動で本サイトのカスタム css を上書き

	
### 8. 作業手順
1. 各自ローカルリポジトリの master にチェックアウト
2. 新たにトピックブランチを切る前に必ずリポジトリを最新化すること

    ```
    $ git pull
    ```

3. master ブランチからトピックブランチを切る

    ```
    $ git checkout -b <new branch name>
    ```

4. 作業が完了したら、変更内容をステージングにあげる

    ```
    $ git add <file name>

    or

    $ git add -A
    ```

5. 担当した issue 番号をコミットメッセージの末尾に付与して、コミット

    ```
    $ git commit -m “set variables in _config.scss #12”
    ```

6. push する

    ```
    $ git push
    ```

7. Pull Request 作成、チェック、master にマージ(自動デプロイ)
8. issue をクローズ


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