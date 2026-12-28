---
title: "移動の記録を「地下鉄路線図」にする ―― Gradle なし、45 KB の Android アプリ"
emoji: "🚇"
type: "tech"
topics: ["android", "javascript", "canvas", "claudecode", "個人開発"]
published: true
---

自分の移動を 1 分ごとに記録する Android アプリを作りました。名前は「ライフレコーダー」です。1 日の道のりを、地図でも、地下鉄の路線図のような絵でも見られます。  

![左は地図、右は路線図。同じ 1 日の記録](/images/life-recorder-metro-map/screens.png)

コードは Claude Code が書きました。私がしたのは、欲しい物を言うことと、使って文句を言うことです。この記事の下書きも Claude Code が書き、私が確かめました。  

ここに書くのは、ほかでも使えそうな 3 つです。  

- 道のりを路線図に変える方法（動くコード付き）
- Gradle を使わない APK の作り方
- 使ってみて分かった失敗

## 何分でできたか

2026 年 12 月 27 日の、会話と記録の時刻です。  

| 時刻 | できごと |
|---|---|
| 17:39 | 車の中から「現在位置を調べられますか」と聞く。答えは「できない」 |
| 17:52 | Web ページを 1 枚作ってもらい、位置を 1 回だけ調べられるようになる |
| 17:57 | 「スマホのアプリにしてください。常駐、定期的に申告、停止と再開」と頼む |
| 18:07 | スマホで最初の位置を記録 |
| 20:07 | 「地点に触ると、私の解説が出るように」と頼む。20:19 に確認 |
| 22:41 | 「見た目をかっこよく」と頼む |
| 23:00 | 「地下鉄路線図みたいな版も」と頼む。23:26 に確認 |

頼んでから最初の記録まで、10 分弱です。  

## 路線図にする

地図は、距離と方角が正しい代わりに、近くの用事が 1 か所に固まり、長い移動が画面を占めます。1 日を振り返るときに知りたいのは、距離よりも**順番**です。  

路線図は、その逆の絵です。やることは 2 つだけです。  

1. **距離を捨てて、順番を残す。** 東西と南北を別々に並べ直し、「何番目の線に乗るか」だけを決めます  
2. **線の向きを限る。** 水平・垂直・45 度だけでつなぎます  

見本です。`node metro.js > metro.svg` で動きます。  

```js:metro.js
// 通った順に並べた駅。x は東へ、y は南へ増える（単位は km。値は、おおよそ）
const stops = [
  { name: "東京", x: 0, y: 0 }, { name: "上野", x: 0.9, y: -3.6 }, { name: "浅草", x: 2.8, y: -3.7 },
  { name: "浜町", x: 2.0, y: -0.8 }, { name: "秋葉原", x: 0.6, y: -1.9 }, { name: "東京", x: 0, y: 0 },
];
const stations = [...new Map(stops.map((s) => [s.name, { ...s }])).values()]; // 同じ場所は 1 駅

// 1. 距離を捨て、順番だけ残す。近い値は同じ線に乗せ、広い隙間だけ 2 マス空ける
function squeeze(axis, near, far) {
  const all = [...stations].sort((a, b) => a[axis] - b[axis]);
  let line = 0, first = all[0][axis], last = first;
  for (const s of all) {
    if (s[axis] - first > near) { line += s[axis] - last > far ? 2 : 1; first = s[axis]; }
    s[axis + "Line"] = line; last = s[axis];
  }
}
squeeze("x", 0.2, 1.2); squeeze("y", 0.2, 1.2);

// 2. 駅と駅を、水平か垂直 → 45 度 → 水平か垂直、の 3 本でつなぐ
function route(a, b) {
  const dx = b.xLine - a.xLine, dy = b.yLine - a.yLine;
  const m = Math.min(Math.abs(dx), Math.abs(dy)), rest = Math.max(Math.abs(dx), Math.abs(dy)) - m;
  const sx = Math.sign(dx), sy = Math.sign(dy), flat = Math.abs(dx) > Math.abs(dy);
  const c = flat ? [a.xLine + sx * rest / 2, a.yLine] : [a.xLine, a.yLine + sy * rest / 2];
  return [[a.xLine, a.yLine], c, [c[0] + sx * m, c[1] + sy * m], [b.xLine, b.yLine]];
}

const of = (name) => stations.find((s) => s.name === name), cell = 90, px = (v) => v * cell + 50;
const lines = stops.slice(1).map((s, i) => {
  const points = route(of(stops[i].name), of(s.name)).map((p) => p.map(px).join()).join(" ");
  return `<polyline points="${points}" fill="none" stroke="hsl(${250 + i * 40} 90% 65%)" stroke-width="10" stroke-linejoin="round" stroke-linecap="round"/>`;
});
const dots = stations.map((s) => `<circle cx="${px(s.xLine)}" cy="${px(s.yLine)}" r="9" fill="#fff"/><text x="${px(s.xLine) + 15}" y="${px(s.yLine) + 22}" fill="#fff" font-size="15">${s.name}</text>`);
const w = px(Math.max(...stations.map((s) => s.xLine))) + 80, h = px(Math.max(...stations.map((s) => s.yLine))) + 50;
console.log(`<svg xmlns="http://www.w3.org/2000/svg" width="${w}" height="${h}"><rect width="100%" height="100%" fill="#0d1320"/>${lines.join("")}${dots.join("")}</svg>`);
```

![見本の出力。東京・上野・浅草・浜町・秋葉原を回る路線図](/images/life-recorder-metro-map/metro.png)

`squeeze` が 1、`route` が 2 です。x と y を別々に扱うので、「A は B より東」という関係は壊れません。  

### 見本のままでは困ること

絵をよく見ると、東京から上野へ行く線が、寄っていない秋葉原を通っています。路線図としては嘘です。アプリでは、次の 4 つを足しました。  

- **曲がる場所を 3 通り試す。** 真ん中で曲がる、先に曲がる、後で曲がる。ほかの駅や線に重なる数を数え、いちばん少ないものを選びます
- **2 つの駅が同じ点に落ちたら、線を 1 本増やす**
- **同じ区間を往復したら、線を横にずらして並べる**
- **150 m 以内は同じ駅とみなす。** 名前ではなく、距離で決めます

最適な配置を解いてはいません。1 日の用事は数か所なので、3 通りで足りています。駅が何十にもなれば、足りなくなるはずです。  

## Gradle を使わずに APK を作る

画面は HTML 1 枚で、WebView に出しています。外部のライブラリーは使っていません。それなら、Android SDK の道具を順に呼ぶだけで APK になります。  

```bash
aapt2 compile --dir res -o res.zip
aapt2 link -I android.jar --manifest AndroidManifest.xml -A assets -o a.apk res.zip
javac --release 17 -cp android.jar -d classes $(find java -name '*.java')
d8 --release --min-api 33 --lib android.jar --output dex $(find classes -name '*.class')
(cd dex && zip ../a.apk classes.dex)
zipalign -f 4 a.apk b.apk
apksigner sign --ks my.keystore --out app.apk b.apk
```

（実物のスクリプトから、版の番号や鍵の用意を省いたものです。実物では `zip` の代わりに Python の `zipfile` を使っています。）  

できた APK は 45,640 バイトでした。  

Java が受け持つのは、画面を閉じても続く記録（フォアグラウンドサービス）、保存、送信だけです。見た目は全部 HTML 側なので、PC のブラウザーに架空の道のりを入れて試せます。スマホに入れ直さずに見た目を直せたのは、このおかげです。  

## 位置は、中継のサーバーにも読ませない

記録は 5 分ごとに自宅の PC へ送ります。間に中継のサーバーがありますが、中身は読めません。スマホが自宅の PC の公開鍵で封をし、開けられるのは自宅の PC だけです。暗号の部品は、Java の標準にあるもの（ECDH P-256 と AES-256-GCM、鍵の導出は HMAC-SHA256 を使う HKDF）を組み合わせました。  

もう 1 つ決めたのは、**自宅が「受け取った」と返事するまで、スマホが記録を捨てない**ことです。電波の無い所で送信に失敗しても、次の回に同じものをまた送ります。二重に届いた分は、通し番号で捨てます。  

その日の 18:07 から 23:58 までの記録は 561 件です。2 分半を超える抜けは、19:07 からの約 5 分が 1 回だけでした。  

## 使って初めて分かった失敗

**道のりが「ミミズ」に見えた。** 1 分ごとの点を、立体的な玉で描いていました。引いて見ると玉が詰まり、輪の並んだミミズになります。隣の玉との間隔を測り、詰まっているときは玉を消して線だけにしました。近づくと、また出てきます。  

**1 回の滞在が 2 回に割れた。** アプリを更新すると、記録が一瞬止まります。それを「いったん離れた」と数えていました。3 分以内に再開したら、続きとみなします。  

どちらも、作る前に仕様として書けたとは思えません。  

## まだ分かっていないこと

- 一日中使ったときの電池の減り方。その日はカーナビも使っていたので、このアプリの分だけを分けられません
- スマホを再起動した後に、自動で再開するか
- 何か月分もためたときの動き

アプリは配っていません。APK に、自分のサーバーへ書き込むための合言葉が入っているからです。  

地図のデータは、国土地理院のベクトルタイル提供実験を使っています。  
