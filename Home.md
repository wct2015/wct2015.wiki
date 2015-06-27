## 制作にあたって

- [環境構築について](https://github.com/featherplain/wct2015/wiki/%E7%92%B0%E5%A2%83%E6%A7%8B%E7%AF%89%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [コーディングルール](https://github.com/featherplain/wct2015/wiki/%E3%82%B3%E3%83%BC%E3%83%87%E3%82%A3%E3%83%B3%E3%82%B0%E3%83%AB%E3%83%BC%E3%83%AB)
- [Slack & GitHub 運用ルール](https://github.com/featherplain/wct2015/wiki/Slack-&-GitHub-%E9%81%8B%E7%94%A8%E3%83%AB%E3%83%BC%E3%83%AB)
- [コンテンツの表記について](https://github.com/featherplain/wct2015/wiki/%E3%82%B3%E3%83%B3%E3%83%86%E3%83%B3%E3%83%84%E3%81%AE%E8%A1%A8%E8%A8%98%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6)
- [参考資料](https://github.com/featherplain/wct2015/wiki/%E5%8F%82%E8%80%83%E8%B3%87%E6%96%99)

### 使用するテーマ

#### WordCamp Base Redux

デフォルトで必要最低限スタイルが当てられているので、これを継承して、Jetpack で スタイルを上書きする形でカスタム CSS を設定

#### 参考サイト

同テーマで作られたものだと、

- [https://la.wordcamp.org/2015/](https://la.wordcamp.org/2015/)
- [https://montreal.wordcamp.org/2015/](https://montreal.wordcamp.org/2015/)

あたりがウィジェットをうまく使ってきれいに作られているので、参考にする

その他の WordCamp サイトは[こちら](https://github.com/featherplain/wct2015/wiki/%E5%8F%82%E8%80%83%E8%B3%87%E6%96%99)

Foundation のドキュメント: [http://foundation.zurb.com/docs/](http://foundation.zurb.com/docs/)

### 注意事項

[dploy.io](http://dploy.io) を利用してこのリポジトリの master ブランチの変更をテストサイトに自動デプロイするように設定しています。作業時は**必ず master からブランチを切って**作業するようにしてください。master への push, merge, pull request は必ずテストで検証してから行ってください。