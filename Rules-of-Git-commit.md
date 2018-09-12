# 概要
GitRepositoryにコミットする時のルール

# 前提条件
以下の前提条件を満たすように設定を行う。

## `.gitconfig`

最低限以下の記述を行っておこう！

```
[branch "master"]
        merge = refs/heads/master
[user]
        name = keitakn
        email = keita.koga.work@gmail.com
[core]
        autocrlf = false
```

`name` と `email` はGitHubのアカウント名、メールアドレスに合わせる事！そうしないと誰がコミットしたか正確に記録されないし、GitHubの草も生えない。。

## コミットメッセージフォーマット

```
1行目： [変更内容の種類（後で説明します）] [GitHubのissueNUmber] 変更内容の要約（タイトル、概要）
2行目： 空行
3行目以降： 変更した理由（内容、詳細）
```

必須なのは1行目だけ、1行だけで簡潔に分かるのがベストだしそうすべきだが、詳細説明が必要な場合は3行目以降に詳細なメッセージを書いていく。

### 1行目

こんな感じ↓

```
⬆️ #16 ○○ライブラリ最新版の機能を利用したかったので最新版にUpdate
```

最初の絵文字は [prepare-commit-msg](https://gist.github.com/keitakn/4a5e687496825fd81e3095d872e4bc7b) を参照、`#16` はGitHubのissue番号を入れる。

これを手作業でやるとやってられないのでhookスクリプトとして [prepare-commit-msg](https://gist.github.com/keitakn/4a5e687496825fd81e3095d872e4bc7b) を利用する。

以下に手順を記載する。

- [prepare-commit-msg](https://gist.github.com/keitakn/4a5e687496825fd81e3095d872e4bc7b) の内容を 
  `/usr/local/etc/git-hooks/` にコピーして配置する  
- `peco` をインストールする  
  `brew install peco` を実行すればOK。
- `git config --global core.hooksPath /usr/local/etc/git-hooks/` を実行する  
  これを実行すると `.gitconfig` に設定が追加される。

ここまで実行すれば `git commit` を実行した時に以下のような画面が表示されるハズ。

<img width="832" alt="step2" src="https://user-images.githubusercontent.com/11032365/45304171-7930ff00-b552-11e8-9d9c-1455f3264dc4.png">

方向キーでコミット種別を選択してEnterを押すと↓

<img width="832" alt="step3" src="https://user-images.githubusercontent.com/11032365/45304210-906fec80-b552-11e8-9420-a6d484312e35.png">

こんな感じでGitHubのissue番号を自動で挿入してくれる。

GitHubのブランチ名にissue番号が入っていない場合はissue番号の自動挿入はスキップされてしまう。 [Create Pull Request Rule](https://github.com/nekochans/nekochans/wiki/Create-Pull-Request-Rule) に載っているブランチの命名ルールに従ってブランチを作成する必要がある。

`feature/{issueNumber}/{value}` もしくは `bugfix/{issueNumber}/{value}` である。

### 3行目

ここは任意なので補足情報等があれば追加する。

全部まとめると↓のような感じになるハズ