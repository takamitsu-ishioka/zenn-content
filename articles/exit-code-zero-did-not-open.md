---
title: "「開きました」「開いていません」―― 失敗すると「成功」、成功すると「失敗」と報告するコマンドの話"
emoji: "🚪"
type: "tech"
topics: ["wsl", "git", "shellscript", "claudecode", "個人開発"]
published: true
---

自分で作った AI の環境を試していたときの、本当の会話です（抜粋）。  

> **私**: 憲法を見せてください
> **AI**: 憲法の画面をブラウザーで開きました。
> **私**: 開いていません。
> **AI**: すみません。道具は「開きました」と報告しましたが、実際には開いていなかったのですね。

AI（Claude Code）は、でたらめを言ったのではありません。呼んだ道具が「開きました」と表示し、正常に終わったので、それを信じただけです。  

この 2 日間で、こういう「ウソの報告」に 3 回出会いました。どれも手元で再現できます。  

先に、言葉を 1 つだけ。コマンドは、終わるときに**終了コード**（exit code）という数字を返します。**0 なら成功、0 以外なら失敗**、というのが UNIX や Linux の約束です。画面には出ませんが、スクリプトも AI も、この数字を見て「うまくいった」と判断し、次へ進みます。  

## 1. 開かないのに「成功」、開くのに「失敗」

WSL から Windows のブラウザーでファイルを開く道具の話です。使っていたのは、この呼び方でした。  

```bash
rundll32.exe url.dll,FileProtocolHandler "file://wsl.localhost/Ubuntu/home/me/a.html"
```

https の URL なら、これで開きます。ところが、WSL の中のファイルだと、何も起きません。エラーも出ません。  

そこで、別の呼び方と比べました。「開いたか」は、Windows 側で窓の題名を見て確かめています。  

| 呼び方 | 本当に開いたか | 終了コード |
|---|---|---|
| `rundll32.exe url.dll,FileProtocolHandler "file://wsl.localhost/…"` | 開かない | **0（成功）** |
| `explorer.exe "$(wslpath -w a.html)"` | 開く | **1（失敗）** |

きれいに逆です。終了コードで判定する限り、必ず間違えます。  

`rundll32` は、存在しないファイルを渡しても 0 を返しました。「開けたか」ではなく、「頼み終えたか」を返しているように見えます（推測です）。  

直した道具は、ファイルなら `explorer.exe` を使い、終了コードは見ません。表示する文も変えました。  

```diff
- 開きました: file://wsl.localhost/...
+ 開くよう Windows に頼みました: \\wsl.localhost\...
+ 次に: 画面に出なければ、上のパスをコピーして、ブラウザーのアドレス欄に貼ってください。
```

道具が知っているのは「頼んだ」ことだけです。だから、そこまでしか言わせません。  

なお、`explorer.exe` に `.exe` や `.cmd` を渡すと実行してしまうので、受け付ける拡張子を絞りました。  

## 2. ファイルを壊して、「成功」で終わる git pull

配った道具を利用者が自由に直しても、更新が止まらないようにしたい。最初に考えたのは、git の `merge.autoStash` でした。手元の変更をいったん退避して、更新してから戻してくれます。  

両方が同じ行を直していたら、どうなるか。試しました（git 2.43.0）。  

```bash
cd "$(mktemp -d)"
export GIT_AUTHOR_NAME=t GIT_AUTHOR_EMAIL=t@example.com
export GIT_COMMITTER_NAME=t GIT_COMMITTER_EMAIL=t@example.com
git init -q -b main author
echo 'echo hello' > author/tool.sh
git -C author add . && git -C author commit -qm 1
git clone -q author user

echo 'echo mine'   > user/tool.sh      # 利用者が直す
echo 'echo author' > author/tool.sh    # 作者も直す
git -C author commit -qam 2

git -C user -c merge.autoStash=true pull -q --ff-only
echo "exit code: $?"
cat user/tool.sh
```

```
Created autostash: 5f261a8
Applying autostash resulted in conflicts.
Your changes are safe in the stash.
You can run "git stash pop" or "git stash drop" at any time.
exit code: 0
<<<<<<< Updated upstream
echo author
=======
echo mine
>>>>>>> Stashed changes
```

終了コードは 0、つまり「成功」。でも、`tool.sh` はもう動きません。  

git を責める話ではありません。pull は成功していて、衝突も画面で知らせています。ただ、`git pull && make build`（pull が成功したら build する）と書いたスクリプトは、壊れたファイルのまま先へ進みます。  

結局、更新の道具を自作しました。行が重ならなければ両方を合わせ、重なれば**利用者の版を残して**知らせます。合わせた結果は、シェルスクリプトなら `bash -n` で文法を確かめ、壊れるなら合わせません。（[git_repo_update.sh](https://github.com/takamitsu-ishioka/jibundev/blob/main/bin/git_repo_update.sh)）  

## 3. scrollIntoView の中に、うちの道具がいた

設計図と実物がずれていないかを、リポジトリを検索して調べる道具も作っています。それがある日、「LLint（エルリント。自作の検査の道具）は、PLATON（別の部品）から呼ばれている」と報告しました。  

そんなコードは、まだ書いていません。原因の一つは、これでした。  

```bash
$ echo 'el.scrollIntoView()' | grep -ioE 'llint'
llInt
```

scro**llInt**oView。大文字と小文字を区別しない検索が、ブラウザーの標準の関数の中から、うちの道具を見つけていました。前後に英字が無いことを条件に足して、直しました。  

3 つの中で、これだけは笑いました。  

## 3 つに共通すること

どれも、道具は壊れていません。**確かめたことと、言ったことが違っていた**のです。  

| 確かめたこと | 言ったこと（読み取ったこと） |
|---|---|
| Windows に頼み終えた | 画面が開いた |
| pull が終わった | ファイルは使える |
| 文字の並びがあった | 呼び出している |

ヒトが 1 人で使うなら、画面を見ればすぐに気づきます。でも、AI は道具の出力を読んで次へ進みます。道具のウソは、AI がそのまま、丁寧な日本語にして届けてくれます。  

そこで、AI に使わせる道具では、次の 3 つに気をつけることにしました。  

1. **確かめたところまでしか言わせない。** 「開きました」ではなく「頼みました」
2. **終了コードではなく、結果を見て試験する。** 窓の題名、ファイルの中身、文法
3. **最後に、ヒトが本当に使ってみる。** 1 番目のウソを見つけたのは、自動の試験ではなく「開いていません。」の一言でした

---

この道具が入っている [JibunDev](https://jibundev.starship.jp/?from=zenn2) は、困りごとを Claude Code に話して、自分の道具を作っていく環境です。ソースは [GitHub](https://github.com/takamitsu-ishioka/jibundev) で読めます。ほかにもウソをついている道具を見つけたら、教えてください。  

この記事は、2026 年 12 月 18 日と 19 日の対話の記録をもとに AI（Claude Code）が下書きし、山田喜三郎が確かめました。  
