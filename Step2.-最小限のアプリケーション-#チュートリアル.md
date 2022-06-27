← 戻る: [Step1. 導入 #チュートリアル](https://github.com/AsPulse/TypedHttpAPI/wiki/Step1.-%E5%B0%8E%E5%85%A5--%23%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB)


**(このページは工事中です...)**

<br>

## アプリ開発用のフォルダをつくる
**空のフォルダをつくり、お好みのIDEを起動してください。**  

Gitで管理する場合は、README.mdや.gitignore等々のファイルを作っても大丈夫です。  
もちろん、このチュートリアルはGitリポジトリの中ではなくても進められます。  

![image](https://user-images.githubusercontent.com/84216737/175897158-cd32f118-892c-4e24-9101-0794ddfe187b.png)

<br>

## パッケージのインストール
開発用フォルダの下でターミナルを開き、下のコマンドを入力して`package.json`を作成してください。
```bash
#npmをお使いの方 (yarnって何？な人はこっち！)
npm init -y

#yarnをお使いの方
yarn init -y
```

`package.json`ファイルがあればOK！

<br>

```
補足:
-y とは、initの質問事項を全て「yes」でスキップするオプションです。
単に npm init や yarn init と入力すると、対話形式で項目を入力することができます。
オープンソースにしたり、パッケージとして公開したり場合は、しっかりとこれらの項目を埋めることをおすすめします。
```

<br>

続いて、これらのパッケージをインストールしましょう。

- **TypedHttpAPI**

- **Fastify**  
 TypedHttpAPIが使うサーバープログラムです。  
 Fastify以外にも対応していますが、このチュートリアルでは最も手軽なFastifyを採用します。

- **runtypes**  
 TypedHttpAPIのAPIスキーマを記述するために必要なパッケージです。

- **ESBuild**  
 TypeScriptをビルドするためのツールです。  
 同じくwebpackやtscなど類似のツールを使っても大丈夫ですが、このチュートリアルでは最も手軽な(ry

- **ts-node**  
 TypeScriptを直接動かすためのツールです。

<br>

コマンドではこうなります。
```bash
#npmをお使いの方
npm install typed-http-api fastify runtypes esbuild ts-node

#yarnをお使いの方
yarn add typed-http-api fastify runtypes esbuild ts-node
```

<br>
<br>


## ファイルを作る
![image](https://user-images.githubusercontent.com/84216737/175901090-dd3963d5-3d0a-4be1-a30f-6680f006a6cc.png)

ここでは、  
サーバー用のファイルを`/src/server`に、  
クライアント用のファイルを`/src/client`に置きました。

<br>
<br>

## ビルドシステムを組む
![image](https://user-images.githubusercontent.com/84216737/175905890-2e2359a5-b90a-40d4-b09b-7e1f81938503.png)

この節では、上のような

- `/src/server/index.ts` --> `/dist/server/index.js`
- `/src/client/index.ts` --> `/dist/client/index.js`

の配置でTypeScriptをビルドするのが目標です。
