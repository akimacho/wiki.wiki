# jQuery

http://jquery.com/

http://api.jquery.com/

http://www.buildinsider.net/web/jqueryref

## jQueryを使った開発

1. HTMLを用意する
1. jQueryを読み込む
1. イベントをキャッチ・キャンセルする
1. イベントの発生元から操作対象の要素を特定する
1. 対象要素を操作する
1. コードをプログイン化する

## 既存の環境に影響を与えない

```js
(function ($) {
  var jQuery = $;
  // ...
})(jQuery.noConflict(true));
```

## 属性の指定

```Js
$('[src="http://example.com/"]');
```

## 効率的なCSSセレクタ

1. 要素名やid名で指定する
1. jQuery独自のCSSセレクタを使わない
1. 大量の要素を選択しない

## DOM選択用API

1. $()
1. children()
1. closest()
1. each()
1. end()
1. next()
1. prev()
1. nextAll()
1. prevAll()
1. eq()
1. filter()
1. not()
1. get()

## DOM変更用API

1. before()
1. prepend()
1. append()
1. after()
1. appendTo()
1. attr()
1. addClass()
1. removeClass()
1. toggleClass()
1. css()
1. width()
1. height()
1. remove()
1. offset()
1. html()
1. text()
1. val()
1. data()

## Ajax

1. ajax()
1. get()
1. post()
1. getJSON()
1. done()
1. fail()
1. always()
1. serialize()
1. serializeArray()
1. param()

## Events

1. bind()
1. on()
1. click()
1. toggle()
1. submit()
1. change()
1. focus()
1. blur()
1. hover()
1. unbind()
1. off()
1. trigger()
1. preventDefault()

## エフェクト

1. animate()
1. show()
1. hide()
1. toggle()
1. fadeIn()
1. dadeOut()
1. fadeToggle()
1. fadeTo()
1. slideDown()
1. slideUp()
1. slideToggle()
1. stop()

## ユーティリティ

1. support()
1. browser()
1. each()
1. extend()

---

### send()

フォームで送信された時に呼び出される。バリデーションに使える

https://api.jquery.com/submit/


