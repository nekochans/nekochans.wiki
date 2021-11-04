# 概要
PR作成ルールを記載。

# 前提条件
[prepare-commit-msg](https://gist.github.com/keitakn/4a5e687496825fd81e3095d872e4bc7b) を利用してGitのコミットメッセージが統一されている事。

# 手順

## Step1 ブランチを新規作成

対象のissueを元にしてブランチを作成する。

例えばこの課題、`#16` なので `feature/issue16` がブランチ名のPrefixとなる。
1つのissueに複数のPRが紐づく可能性もある。その為、`feature/issue16/add-redux-logger` のように命名する。

課題のタイプは大きく分けて2つある。ストーリー、バグである。

ストーリーの場合は `feature/issue+{issueNumber}/{value}` のようにブランチ名が命名されるが、バグの場合は `bugfix/issue+{issueNumber}/{value}` となる。

`{value}` の部分は分かりやすければ何でも良い。

<img width="1060" alt="step1" src="https://user-images.githubusercontent.com/11032365/45303099-fa3ac700-b54f-11e8-88a4-6ea17a4e0f54.png">

e.g.
- `git branch feature/issue16/add-redux-logger`
- `git checkout feature/issue16/add-redux-logger`

### 2021年11月4日 追記

`npm version patch` のように実行した際に `release/v1.0.0` のようなブランチ名だとコミットメッセージがおかしくなってしまうので、今後は `issue16` のように `issue+{issueNumber}` とブランチ名を作成しないと [prepare-commit-msg](https://gist.github.com/keitakn/4a5e687496825fd81e3095d872e4bc7b) が反応しないように改修しました。

## Step2 空コミットを行いPRを作成する

PRは早い段階から出すのが望ましい。

早い段階でPRを出せば他のメンバーが見てくれて、もっと良い実装方法を教えてくれるかもしれないし、進捗がよい細かい粒度で周りにも可視化されるのもメリット🐱（情報の可視化はスクラムで最も重要要素の1つ）

ただし1回もコミットしていない段階ではPRの作成は出来ない。

そこで空コミットを行い、PRを早めに作成する。

`git commit --allow-empty` を実行すると空コミットが可能になる。

[prepare-commit-msg](https://gist.github.com/keitakn/4a5e687496825fd81e3095d872e4bc7b) を使っていれば、下記のような画面になるハズだ。

<img width="832" alt="step2" src="https://user-images.githubusercontent.com/11032365/45304171-7930ff00-b552-11e8-9d9c-1455f3264dc4.png">

空コミットの際は `🚧:construction: WIP` を使うので方向キーで選択してEnterを押すとコミットメッセージを入力する画面になる。

<img width="832" alt="step3" src="https://user-images.githubusercontent.com/11032365/45304210-906fec80-b552-11e8-9420-a6d484312e35.png">

コミットメッセージにissue番号である `#16` がある事に注目して欲しい。

[prepare-commit-msg](https://gist.github.com/keitakn/4a5e687496825fd81e3095d872e4bc7b) の中で自動的にコミット番号を挿入してくれている訳だ。

GitHubのissue番号をコミットに含めるとGitHubUI上から対象の課題にアクセス出来るようになるのでコミットメッセージにissue番号を入れておく事が望ましい。

空コミットにあえて任意の追加メッセージを入れる必要はないのでこのままコミット＆pushしてしまおう。

```
git push -v --tags --set-upstream origin refs/heads/feature/issue16/add-redux-logger:refs/heads/feature/issue16/add-redux-logger
```

## Step3 [WIP] 状態のPRを作成する

対象Repositoryのトップに遷移するとPRが作成出来る。（別にここからじゃなくても良いがここから作ると楽）

![step3-1](https://user-images.githubusercontent.com/11032365/45304678-91554e00-b553-11e8-8546-e8581b442ff5.png)

PRを作成するとPRテンプレートが表示されるのでテンプレートに従って情報を入力する。

この時点でまだ確定してない場合は「後で記載する」等と書いておけばおｋ👌

ここで重要な点は2つある。

### PRタイトルに `[WIP]` を付ける（今はDraft Pull Requestがあるのでそれを使う）

WIPはWork in progressの頭文字を取った略語である。
このPRはまだ作業中なのでレビュー対象外だよと周りに示す為、このような頭文字を付ける。

![step3-2](https://user-images.githubusercontent.com/11032365/45304903-1f313900-b554-11e8-9c19-e042ef337c7a.png)

#### 重要情報追記
2019年2月19日に [Draft Pull Request](https://github.blog/jp/2019-02-19-introducing-draft-pull-requests/) 機能がリリースされたので今後はこの機能を利用するのが良さそう。

### `Connect with an issue` でPRをissueに関連付ける

下記のような形にする。

<img width="780" alt="step3-3" src="https://user-images.githubusercontent.com/11032365/45305448-42a8b380-b555-11e8-8ed1-d604c1120940.png">

<img width="797" alt="step3-4" src="https://user-images.githubusercontent.com/11032365/45305456-49cfc180-b555-11e8-8c29-85bd98150ef5.png">

これをやっておかないとZenHubのボードで見た時に関連付けされないので見にくいので必ず実施。

他にも `Assignees` に自分を設定、`Reviewers` にレビュアーを設定するがこれは後でやってもおｋ👌
その他の項目は基本的にissueに紐付いているので入力なしでおｋ！

`Create Pull Request` で作成しよう🐱！

作成したPRはこんな感じです↓

https://github.com/nekochans/redux-next-boilerplate/pull/20

ZenHubのボード上で見るとちゃんとissueとPRが紐付いている事が確認出来る。

<img width="297" alt="step4" src="https://user-images.githubusercontent.com/11032365/45305940-5acd0280-b556-11e8-8670-b6f796b8f007.png">

後はワークフローに従って、開発を進めていきます。ワークフローに関してはここではなく別のページに記載します。