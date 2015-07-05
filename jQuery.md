# jQuery

http://jquery.com/

http://api.jquery.com/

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

## 