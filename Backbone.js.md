* Backbone.Model : データを保持する
* Backbone.Collection : 一連のモデルを扱う
* Backbone.View : データの表示
* Backbone.Router : ハッシュフラグメントを管理する

## Backbone.Model

* extends() : Backbone.Modelの拡張
* initialize() : Backbone.Modelから自動的に呼び出される

defaults : 初期値

```js
// モデルの定義
var Hoge = Backbone.Model.extend({
  // 初期値を設定する
  defaults: {
    name: '', 
  }, 
  // コンストラクタ
  initialize: function() {
    // ... 
  }, 
});
// モデルの初期化
var h = new Hoge({
  name: 'John', 
});
```

モデルが持つ属性値は、attributesプロパティに格納される。set()、get()、has()によりアクセスする。

* set() : 属性を設定する
* get() : 属性値を取得する
* has() : 属性値の存在を調べる

```js
var Contact = Backbone.Model.extend({
        defaults: {
            firstName: '', 
            lastName: '', 
            email: '', 
        }, 
        intialize: function() {
            console.log('Contact.initialize()');
        }, 
    });
    
    var contact = new Contact({
        firstName: 'Alice', 
        lastName: 'Henderson', 
        email: 'alice@example.com', 
    });
    
    console.log(contact.get('firstName'));
    contact.set('firstName', 'Bob');
    contact.set({
        lastName: 'Henderson!', 
        email: 'bob@example.com',
    });

    if (contact.has('aaa')) {
        console.log('aaa exists');
    }
```

## イベント

イベント一覧

http://backbonejs.org/#Events

# 参考

* [backbone](http://backbonejs.org/)
* http://dotinstall.com/lessons/basic_backbonejs
* 