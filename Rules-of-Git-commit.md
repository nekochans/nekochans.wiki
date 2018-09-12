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

全部まとめると↓のような感じになるハズ。

```
⬆️ #16 ○○ライブラリ最新版の機能を利用したかったので最新版にUpdate

利用したかった機能は○○である。○○の機能で使う予定。
see. https://example.com/docs/release-note/20180913
```

## コミットの粒度について
なるべく細く意味のある単位でコミットしていく。

ただしテストが通らないような状態ではコミットしてはいけない。

関数名をリファクタリング → とりあえずコミット とかやると当然その関数を呼び出している箇所はErrorになってしまう。
なので呼び出し元も修正してテストコードをパスする事を確認してからコミットしてあげる必要がある。

Errorになる状態でコミットするのはNGだが、通常に動く範囲であればあまりにコミットを細かくする事に拘ると生産性が落ちるので、程々で良い。

## コミットメッセージに書くべきこと

5W1H `いつ（When）、どこで（Where）、だれが（Who）、なにを（What）、なぜ（Why）、どのように（How）` で言うと、コミットメセージに書くべきなのは、`なぜ (Why) ` の一択。

その他の要素はGitの履歴を見れば分かるから、変更理由を中心にコミットメッセージを考えるのがベストです。

- （参考）[コミットメッセージの書き方](https://medium.com/@risacan/%E3%82%B3%E3%83%9F%E3%83%83%E3%83%88%E3%83%A1%E3%83%83%E3%82%BB%E3%83%BC%E3%82%B8%E3%81%AE%E6%9B%B8%E3%81%8D%E6%96%B9-64aeadd92057)

- （補足1） 対応するissueを見れば、何の為の変更かは大まかには分かるが、一見関係なさそうなところを修正したりする可能性もあるので、やはり理由を中心に書いておいたほうが良いだろう。
- （補足2） Lintの修正を当てただけとか、理由を書くのが難しいケースもあるのでその場合は `Lintの整形を忘れていたので適応` とかで良いと思う。