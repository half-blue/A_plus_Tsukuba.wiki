
>コードは他の人が最短時間で理解できるように書かれなければならない。

「リーダブルコード（Dustin Boswell & Trevor Foucher)」より。

# はじめに
この説明は下書きです。追加削除は自由に行えます。

# リファクタリングの目的
誰でも読めばわかるコードを目指します。そして、たいていの場合で美しいコードは良いアルゴリズムとなります。

リリースまでにスパゲッティ状態のA＋つくばのコードをきれいにします。

## フロントエンド
フロントエンドのコード(HTML/CSS/JS)の多くは問題を抱えています。

美しくすることに加えて、とくに以下の目標に従い、コードを書き直します。
 - `Vue@2`から`Vue@3`に移行します。
```
new Vue({
  el: '#app',
  ...
})
```
は
```
Vue.createApp({
  ...
}).mount('#app')
```
と変更する必要があります。`refactoring_main`ブランチはVue3に変更されていますが、
あまりにも破壊的な変更を伴うため、`load_javascript.html`にVue2をコメントアウトして残しています。
 - <s>`vue.min.js`</s>で動作できるようにします。
   - Vue3では`*.prod.js`が本番バージョンらしい。
 - 通常の操作において、エラー・警告がでないコードにします。
 - 宣言的UI(宣言的レンダリング)を心がけます。
   - JS側でHTMLを変更するとHTMLを見ただけではどんな表示になるのかわからなくなります。`v-on`や`v-if`、`v-for`を活用し、`addEventListener()`やJSによるDOM操作を減らします。
 - `var`ではなく`let/const`を使いましょう。
   - `const`はいわいる定数とは異なり、「オブジェクト自身の再代入の禁止」を意味します。オブジェクトのフィールドなどは変更できます。
 - `v-on`と`v-model`は併用しません。
   - [これ](https://qiita.com/simezi9/items/c27d69f17d2d08722b3a)や[これ](https://qiita.com/JetNel0/items/8aa1de448a16eb0c5e42)を見るとなぜまずいかわかります。
 - cokkieの操作は[`js-cokkie`](https://github.com/js-cookie/js-cookie)を使うといいかもしれません。CDNで導入できると思います。
   - `refactoring_main`ブランチには導入されています。 
 - JavaScript標準の関数構文(`function`)を利用し関数を定義する場合、名前空間の利用を検討してください。
```JavaScript
//名前空間の例
const HOGEAPP = {}

HOGEAPP.piyo = function(n) {
    //n回"piyo"と表示する
    for (let i = 0; i < n; i++) {
        console.log("piyo!");
    }
}

//HOGEAPPという名前空間を用いることで、グローバル空間にpiyoという名前を定義せずに済む。
HOGEAPP.piyo(4);
```
 
## バックエンド
バックエンドはそもそもコード量が少ない(これはいいこと)のですが、問題はあります。
 - セキュリティの問題を点検します。
 - `docstring`と`Type hint`を書きます。
 - 長い関数は処理を分割すべきでしょう。

# リファクタリングの方法
[プロジェクト](https://github.com/orgs/half-blue/projects/1)を利用してタスク管理します。

**また、`Vue`のバージョン変更を伴う関係で、すべてのフロントコードの検査が終わるまで`main`にマージしないでください。**
かわりに`refactoring_main`ブランチを`main`として利用します。

1. リファクタリングしたいor**してほしい**コードがあれば、issueを、`Todo`に追加してください。
2. リファクタリングを行う人はissueにその旨を書き込み、`In progress`に移動し、作業してください。ブランチ名は`refactoring-issue-N`とするとわかりやすいでしょう。また、コミットメッセージ末尾に`#N`とつけるとissueにコミットをリンクできますのでご活用ください。
3. `refactoring_main`ブランチへのPRを出して(mergeしない)、レビューを受けて欲しい人を右のReviewersから選ぶ。この時、レビュワーはコードの変更をいとわないでください。また、レビュワーは原則ローカルで動作を確認の上評価を出してください。
4. レビュアー1人以上がOKを出したらPR出した本人がmergeする。この時、レビューをする人はsuggest commentを積極的に。
5. issueを閉じてdoneにする。 