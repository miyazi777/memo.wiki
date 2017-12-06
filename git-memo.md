## ファイルの変更履歴を表示
g diff --stat HEAD~1 HEAD


## 直前のaddを取り消し
g reset HEAD

## 直前のコミットを取り消し
g reset --soft HEAD~1

## リモートオートブランチを取得
git fetch
git checkout -b feature/issue_xxx origin/feature/issue_xxx

## リモートブランチをローカル環境に引っ張ってくる
git checkout -b hoge origin/hoge

## ローカルブランチをリモートブランチで上書きする
git fetch origin feature/issue_915
git reset --hard origin/feature/issue_915

## pullとrebaseを同時に行う

hoge branchにいて、developmentブランチの先頭からrebaseしたい時は以下のコマンドでdevelopmentのpullとrebaseを同時に行う
```
git pull --rebase origin development
```

## cherry-pickの実例

* チェリーピックを適用したいブランチに移動する
* git log --onelineでログを表示
* git cherry-pick <commit-hash>でコミットを適用

### 実例
feature/re_prepressの３つのコミットをhotfix/prepressに適用

feature/re_prepressのログ
```
a6a57e7 ステータス更新時の不要なコードを削除
6f8aa40 ステータスチェックのリファクタリング
330839e 再プリプレス対応
c27549a Fix payment record counter
4104abb Merge branch 'master' into development
```

```
g checkout hotfix/prepress  # hotfixブランチへ移動
g cherry-pick 330839e
g cherry-pick 6f8aa40
g cherry-pick a6a57e7
```

## pecoとの連携
例えば、下のようなコマンドでブランチを切り替えることができる。
```
git checkout B
```

.zshrc
```
alias -g B='`git branch | peco --prompt "GIT BRANCH>" | head -n 1 | sed -e "s/^\*\s*//g"`'
```

### 参考サイト
http://qiita.com/Kuniwak/items/b711d6c3e402dfd9356b


## サブコマンドのalias
以下のようにサブコマンドのエイリアスを設定することが可能

```
g co hoge
```

.zshrc
```
alias g='git'
git config --global alias.co 'checkout'
```

## 削除ファイルを復活させる
* 復活させたいファイルが含まれているコミットハッシュを調べる(git log --onelineなどで)
* 以下のような形で復活させたいファイルをcheckoutする

```
git checkout <commit-hash> -- <file-path>
```

example
```
git checkout 098a59d -- db/migrate/20160620085148_create_warehousing_records.rb
```

## ブランチを指定してcloneする
git clone -b <branch-name> <github-url>

