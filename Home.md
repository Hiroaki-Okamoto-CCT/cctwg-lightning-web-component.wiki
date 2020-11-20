作成中
Github
https://github.com/Hiroaki-Okamoto-CCT/cctwg-lightning-web-component.git

参考文献
- [SalesforceでReactを使う](https://qiita.com/stomita/items/88f7cfcf1b7261140c89)
- [Web Components](https://nulab.com/ja/blog/cacoo/web-components/)
- [Single Page Application(SPA)](https://digitalidentity.co.jp/blog/creative/about-single-page-application.html)
- [LWCのTrailhead](https://trailhead.salesforce.com/ja/content/learn/modules/lightning-web-components-basics?trail_id=lex_dev)
- [Lightning Design System](https://trailhead.salesforce.com/ja/content/learn/modules/lightning_design_system)
- [公式](https://developer.salesforce.com/docs/component-library/documentation/ja-jp/48.0/lwc/create_components_compose)：網羅的に記載されているが初見には内容がかなり難しい
- [TerraSkyブログ](https://base.terrasky.co.jp/articles/Rv0Hm)：全体的概要をわかりやすく解説してくれている
- [入門メモ（Qiita）](https://qiita.com/yukihigasi/items/9d5f47a3bbde404f05b4)：こちらも概要をまとめてくれている
- [LWC](https://qiita.com/TaigerAndDragon/items/4cfad94968b01feea0ed)：@wireや@trackなどの属性やjsを使ったクラスの書き方などが詳しい
- [デザイン（SLDS）](https://www.lightningdesignsystem.com/)：Salesforce Lightning Design Systemに基づくCSSの使い方を載せてくれている。ボタンやリスト、カードなどの逆引きにも使える

スケジュール：12/4
タイトル：Hello World
- 概要／環境構築
    - 概要(1000)
        - 背景（リリース時期とか謳い文句、現状）
        - Why（既存構成（Visualforce、Auraコンポーネントの違い））
        - Lightning Web Component(LWC)はReactやVueなどのように、リアクティブなUIを持つWEBアプリ≒Single Page Application(SPA)を構築するのに適したSalesforceにおけるUI構築技術であり、Web Componentsを根底に実現されている。
    - メリット(500)
        - なぜLightning Web Componentを選んだのか？LWCにする事でどんなメリットが
        - パフォーマンス：ページを構成する部位（コンポーネント）ごとにデータ取得
            - 従来のVisualForceを使ったMVCモデルでは、ページとModelが基本的に1対1で対応しているため、Modelに紐づくデータを更新した場合、ページ全体の更新処理が発生してしまう（方法によるが）。一方でLWCのようなコンポーネント指向のアーキテクチャを取ることで、ページ内の各コンポーネントに対してデータを紐づけることが可能となるため、データの更新が発生した場合でも、再描画の対象となるのはそのデータに紐づくコンポーネントに限定できるため、再描画の負荷が抑えられる
        - 保守性
            - 描画と処理が1つのコンポーネント内で完結する構造となっているため、インプットとなるデータさえインタフェース通りに渡すことで、様々なページやコンポーネントで同じコンポーネントを使いまわすことが可能になる。また変更の影響が外部のコンポーネントやページに及びにくく、安全な変更が行えるうえに、処理はjsファイルに局所化できるために、テストの容易性も高い
       - Lightning Design System(LDS)との親和性（Lightningエクスペリエンス：Salesforce Lightningに則ったUI仕様）
            - LWCではデフォルトでLDSのユーティリティを使用することができる。これによってSalesforce LightningにのっとったUI仕様を容易に実現することが可能となる。また、Salesforceがデフォルトで用意しているボタンやアイコンなどのAura Componentも自由に使用することができるため、UI構築の敷居を大幅に下げることができる
    - デメリット(250)
        - 初期読み込み：一般的には初期読み込みからJSによってページが構築されるまでの時間が長い（Salesforceでは不明）
        - 情報量がまだ少ない：ReactやViewなどと比べると情報量やライブラリの数が少ない。
        - データ管理の仕組みが整っていない（？）：ReduxやVuexのような洗練されたデータ管理の仕組みが存在しないため、大規模なSPAとなるときっと苦労する
        - 技術者が少ない
    - コンポーネントのつくり方／環境構築(500)
- コンポーネントのシーケンス（Lifecycle）(750)
    - Salesforceリソースの取得方法とタイミング
- サーバー間通信(MVC)とJSのAJAX(MVVM)との違い（セキュリティ）(750)
- コンポーネント間のデータ受け渡し
    - 親から子供へのデータアクセス（参照、更新）
    - 子供から親へのデータアクセス（参照、更新）
    - 兄弟へのデータアクセス（参照、更新）> 
- デザインで使えるテンプレート(SLDS)
    - モーダル
- Sample    

- 課題
    - 他のフレームワークに比べて使えるモジュールが少ない（NPMで取ってこれるパーツ）
    - コンポーネント間データ受け渡しは必ずリレーする必要があるのか？