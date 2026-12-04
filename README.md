# SCOREBOARD SUPPORT

## 環境

マインクラフト統合版、ScriptApi で使用できるライブラリです。

## 注意点

manifest.json にある entry 欄には、自分のファイル名ではなく、"entry": "scripts/dist/bundle.js" となるように書いてください

## 使用言語等

JavaScript、@minecraft/serverで制作しようと考えました。

## 実行方法

- 初めての場合 <br>

  ```cmd
  npm install https://github.com/nato-git/ScoreboardSupport-in-scriptapi.git
  ```

  ```cmd
  npm install --save-dev esbuild
  ```

  ```js
  import * as score from 'scoreboard-support';
  ```

  scripts ファイル内に dist ファイルを作成

  package.json に次のように記入

  ```json
  {
    "scripts": {
      "build": "esbuild scripts/(あなたのjsファイル名) --bundle --outfile=scripts/dist/bundle.js --format=esm -- external:@minecraft/server --external:@minecraft/server-ui"
    },

    "dependencies": {
      "@minecraft/server": "^2.4.0",
      "scoreboard-support": "git+https://github.com/nato-git/ScoreboardSupport-in-scriptapi.git"
    },

    "devDependencies": {
      "esbuild": "^0.27.2"
    }
  }
  ```

- アップデートをする場合 <br>

  ```cmd
  npm update scoreboard-support
  ```

- 終了後
  ```cmd
  npm run build
  ```

## 使用例

```js
score.add_score('apple', player, 5);
```
player に apple を 5 加算

```js
score.get_score('banana', player);
```
player の banana スコアの数値を取得

## 内容

- スコアボードの値の取得 get_score
- 値の増加 add_score
- 値の設定 set_score
- オブジェクトの作成 create_score

## 制作背景

ScriptAPIで制作している際にスコアボードの操作が少し難しく、もっと簡単に操作できるようにしたいと考え、制作しました。

## 更新日

2026/12/04
