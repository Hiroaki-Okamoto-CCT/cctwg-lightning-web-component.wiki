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
        - 環境構築
          - LWCはTrailheadなどにおいても[VSCode](https://code.visualstudio.com/)を使うことを前提としているため、ここではVSCodeで環境構築する手順を記載する
           1. VSCodeをインストールしていない場合はインストールする
           2. [Salesforce Extension Pack](https://marketplace.visualstudio.com/items?itemName=salesforce.salesforcedx-vscode)をVSCodeの拡張機能としてインストールする
           3. VSCode上で[コマンドパレット](https://code.visualstudio.com/docs/getstarted/userinterface#_command-palette)を`CTRL+SHIFT+P`で開き、`SFDX: Create Project with Manifest (SFDX: マニフェストファイルを使用してプロジェクトを作成)`を実行する。このコマンドによって、Salesforce開発に必要なファイルとフォルダ構成が自動生成される。
※「with Manifest」とするのはSandBoxや本番環境を使う場合はManifestファイルでソースの追跡が必要なため
           4. テンプレートは「標準」を使用する
           5.  `SFDX: Authorize an Org (SFDX: 組織を認証)`で組織を認証する
           6.  `SFDX: Retrieve Source in Manifest from Org (SFDX: マニフェストファイルのソースを組織から取得) `で組織のソース一式を取得
        - LWCコンポーネントの作成
           - VSCode上の「LWC」ディレクトリを右クリックし「SFDX:Create Lightning Web Component」を選択すると`html`, `js`, `meta`ファイルがそれぞれ生成される

           1. コンポーネントクラスの定義
              - まず、Javascriptファイルにコンポーネントクラスを定義する。クラスは`LightningElement`を継承し作成する必要がある
              ```:lwcSettingWizard.js
              import { LightningElement, track } from 'lwc';
              
              export default class LwcSettingWizard extends LightningElement {
              }
              ```

           2. 変数定義
              - データを格納する変数をクラス内に定義する。クラス内に定義した変数は、同コンポーネントのhtmlソースから参照が可能となる。

              ```:lwcSettingWizard.js
              export default class LwcSettingWizard extends LightningElement {
                  basicSettings;
              }
              ```
              
              - 変数を外部のコンポーネントにも公開したい場合、`@api`属性を付与する
              
              ```:lwcSettingWizard.js
              import { LightningElement, api } from 'lwc';
              export default class LwcSettingWizard extends LightningElement {
                  // 他のコンポーネントに公開する場合
                  @api basicSettings;
              }
              ```
              - クラス内で定義した変数については、変数の値が変更されると、同名のコンポーネント(html）は再レンダリングされる。
           3. データの取得
              - salesforceからデータを取得する方法としては、`@wire`を使うもしくは、Apexクラスのstatic関数を呼び出す方法がある

              ```:lwcSettingWizard.js
              import { LightningElement, track } from 'lwc';
              import getBasicSettings from '@salesforce/apex/SettingWizardControllerStubStep2.getBasicSettings';
              
              export default class LwcSettingWizard extends LightningElement {
                  basicSettings;
                  connectedCallback(){
                      getBasicSettings().then(
                          result=>{
                              this.basicSettings = result;
                          }
                      )
                  }
              }
              ```
           4. ビュー(HTML)の作成  
              -  `template`タグ以下にHTMLを記述する  
              -  `{変数名}`でjsクラスで定義した同名コンポーネントの変数にアクセスができる  
              -  `template`構文を用いて、for分などの独自の処理を実行できる  
              -  別のコンポーネントへのアクセスの際には、ケバブケースでコンポーネントを指定する  
                  -  例：`basicSettingListItem`というコンポーネントを使用する場合、`c-basic-setting-list-item`のように指定する必要がある（「c」は標準ネームスペース）

              ```:lwcSettingWizard.html
              <template>
                  <div class="container">
                      <template for:each={basicSettings} for:item="basicSetting">
                          <c-basic-setting-list-item
                              key={basicSetting.Id} 
                              basic-setting={basicSetting} >
                          </c-basic-setting-list-item>
                      </template>
                  </div>
              </template>
              ```
# コンポーネントのシーケンス（Lifecycle）(750)
LWCのコンポーネントが生成されてから、DOMに挿入されページがレンダリングされるまでには下記のような過程をたどる。LWCではこの過程の途中で任意の処理が行えるように、いくつかのライフサイクルフックが用意されている。
（参考）[ライフサイクルフロー](https://developer.salesforce.com/docs/component-library/documentation/en/lwc/lwc.create_lifecycle_hooks_intro)

![画像の説明](https://github.com/Hiroaki-Okamoto-CCT/cctwg-lightning-web-component/wiki/phase-mount.png)
## ①constructor()
LWCでは、構築の初段階としてDOMに挿入する空のElemenを生成する(`document.createElement`相当)。
そのあとに、javascriptで定義したコンポーネントのインスタンスが生成され、最初のライフサイクルフックである`constructor`が呼び出される。


### できること
- クラスのプロパティに値を設定する
```js
import { LightningElement, track } from 'lwc';

export default class LifeCycle extends LightningElement {
     @track variable;    
     constructor() {
        super();
         this.variable = "test";
     }
}
```
- APEXメソッドの呼び出し
```js
import { LightningElement, track } from 'lwc';
import getContactList from '@salesforce/apex/ContactController.getContactList';

export default class LifeCycle extends LightningElement {
    @track contacts;
    constructor() {
        super();
        getContactList()
            .then(result => {
                this.contacts = result;
            })
           
    }

}
```

### できないこと
- @api属性を持つPublic変数に対して操作を行うこと（まだ親コンポーネントからのデータを受け取っていないため）
```js
import { LightningElement, track } from 'lwc';

export default class LifeCycle extends LightningElement {
     @track variable;    
     @api prop;
     constructor() {
        super();
         this.variable = this.prop['myData']; // NG! propにはまだデータは渡されていない
     }
}
```
- 自身のElementの属性や子要素となるElementの操作（自身のElementの属性や子要素となるElementはまだ存在していないため）
```html:html
<template>
    <div>
        sfbgfn
    </div>
    <lightning-button label="check access"></lightning-button>
    <h1>abcd</h1>
</template>
```
```js:js
import { LightningElement, track } from 'lwc';

export default class LifeCycle extends LightningElement {
    @track variable;   
   connectedCallback(){
   // this.templateがundefinedなため、下記コードはNG
  //      console.log(this.template.querySelector('lightning-button'));
  //      console.log(this.template.querySelector('div'));
   }    
}
```

## ②connectedCallback()
DOMに対して要素が挿入された後に、このフックが呼び出される（※）。

参考）[constructorとconnectedCallbackの違い](https://stackoverflow.com/questions/40492330/difference-between-constructor-and-connectedcallback-in-custom-elements-v1/40494899)（stackoverflowだが非常～にわかりやすい）

※レンダリングの有無関係なく、挿入時には必ず呼び出される。例えば、並び替えリストなどの場合、リストが並び替えられたときにフックが呼び出される

### できること
- クラスのプロパティに値を設定する(constructorと同じ）
- APEXメソッドの呼び出し(constructorと同じ）
- @api属性を持つPublic変数に対して操作を行うこと
```js
import { LightningElement, track } from 'lwc';

export default class LifeCycle extends LightningElement {
     @track variable;    
     @api prop;
     constructor() {
        super();
         this.variable = this.prop['myData']; 
     }
}
```

### できないこと
- 自身のElementの属性や子要素となるElementの操作（自身のElementの属性や子要素となるElementはまだ存在していないため）
```html:html
<template>
    <div>
        sfbgfn
    </div>
    <lightning-button label="check access"></lightning-button>
    <h1>abcd</h1>
</template>
```
```js:js
import { LightningElement, track } from 'lwc';

export default class LifeCycle extends LightningElement {
    @track variable;   
   connectedCallback(){
   // this.templateにはアクセスができるが、各要素はすべてnullとなる
        console.log(this.template.querySelector('lightning-button'));
        console.log(this.template.querySelector('div'));
        console.log(this.template.querySelector('h1'));
   }    
}
```
## ③renderedCallback()
要素の描画が完了した後に、このフックは呼び出される。このフックに関しては、前の2つのフックと異なり**子から親**へと呼び出しが連鎖する形となる。
構築フェーズだけではなく、コンポーネントのフィールドが更新⇒再レンダリングされた際にも呼び出される。

### できること
- クラスのプロパティに値を設定する(constructorと同じ）
- APEXメソッドの呼び出し(constructorと同じ）
- 自身のElementの属性や子要素となるElementの操作（描画後のため、要素が存在する）
```html:html
<template>
    {properties}
    <lightning-button label="changePropertiesValues"></lightning-button>
</template>
```
```js:js
import { LightningElement, track } from 'lwc';

export default class RenderedCallbackInLWC extends LightningElement {
    @track properties = 'defaulted when component loads';
    renderedCallback() {
        var button = this.template.querySelector('lightning-button');
        console.log(button.label);
    }
}
```
### 注意点
`renderedCallback`はレンダリングが発生した場合に毎回呼び出されるため、不用意にフィールド値の更新などを行ってしまうと無限ループに陥ることがあるため注意が必要である
```js
export default class App extends LightningElement {
  textValue = "";
  handleChangeText(e) {
    this.textValue = e.target.value;
  }
renderedCallback() {
    // 次のような更新は無限ループを生む
    //  this.textValue = this.textValue + "22";
    
    // 不要な更新を発生させないために、適切にガードする必要がある
    if (!this.textValue) {
      this.textValue = "test";
    }
  }
``` 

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