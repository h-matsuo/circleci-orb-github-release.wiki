## dev version

`master` ブランチ **以外** に push すると CircleCI により自動的にリリースされる。

この場合のバージョン名は `dev:<ブランチ名>` となる。  
例えば，`hoge` ブランチに push した orb は以下のように利用できる：

```yml
orbs:
  github-release: h-matsuo/github-release@dev:hoge
```

**注**：dev version は 90 日で削除される。[公式ドキュメント](https://circleci.com/docs/2.0/creating-orbs/#using-development-versions) 参照。


## prod version

### patch アップデート

`master` ブランチに push することで， CircleCI による自動リリースが可能。   
自動的に patch 番号が 1 つインクリメントされてリリースされる。  
同時に，tag も追加されて本リポジトリに push される。

**注**：誤爆を防ぐため，管理者による approval が必要なように設定している。[Workflows ページ](https://circleci.com/gh/h-matsuo/workflows/circleci-orb-github-release) より approve すること。


### major / minor アップデート

手動でのコマンド操作が必要。  
ローカルで以下のコマンドを実行すること：

```sh
# minor アップデート:
#   minor 番号が 1 つインクリメントされてリリースされる
circleci orb publish increment ./src/orb.yml h-matsuo/github-release minor
```

**注**：手動で tag を追加して push するのも忘れないこと。