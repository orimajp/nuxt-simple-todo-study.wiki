# Nuxt.jsプロジェクト作成
`create-nuxt-app`によりプロジェクト`nuxt-simple-todo-study`を作成します。プロジェクト名は変えていただいても構いません。

```
$ npx create-nuxt-app nuxt-simple-todo-study
```

表示される選択肢を選ぶことにより、適切なプロジェクトが生成されます。

> 表示される選択項目や選択肢はcreate-nuxt-appのバージョンによって変わるため、実行タイミングによっては読み替えなどが必要になります。

```
create-nuxt-app v3.6.0
✨  Generating Nuxt.js project in nuxt-simple-todo-study
Project name: (nuxt-simple-todo-study) 
Programming language: TypeScript
Package manager: Npm
UI framework: None
Nuxt.js modules:    // →未選択
Linting tools: ESLint,Prettier
Testing framework: None
Rendering mode: Single Page App
Deployment target: Server
Development tools:    // →未選択
Continuous integration: None
Version control system: Git
```

# 起動確認
作成したプロジェクトフォルダに移動して、アプリを起動します。

```
$ cd nuxt-simple-todo-study
$ npm run dev
```

ブラウザより、`http://localhost:3000`にアクセスして雛形アプリが表示されるのを確認します。

# エディタで開く or IDEインポート
アプリが表示されたらアプリをCtrl+Cで終了し、エディタやIDEでプロジェクトを開きます。

# Nuxt Composition APIプラグイン導入
## Nuxt Composition APIプラグインをインストール
コマンドプロンプトに戻り、Nuxt Composition APIプラグインをインストールします。

```
$ npm install @nuxtjs/composition-api --save
```

> ちなみにnpmのパラメータは省略形(installがiとか)が多くて混乱します。

## nuxt.config.js修正
エディタで`nuxt.config.js`を開き、`buildModules`に`@nuxtjs/composition-api/module`を追加します。

```
{
  buildModules: [
    '@nuxt/typescript-build',
    '@nuxtjs/composition-api/module', // 追加部分
  ]
}
```

# 起動確認
再度起動確認を行い、画面が表示されることを確認します。

# TypeScript用設定
プロジェクト直下に`types`フォルダを作成し、その下に`vue-shim.d.ts`というファイル名で以下の内容を保存します。

```
declare module '*.vue' {
  import Vue from 'vue'
  export default Vue
}
```