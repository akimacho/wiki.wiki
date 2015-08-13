## 標準出力

`println()`

```swift
println("Hello, world!")
```

## コメント

CおよびC++と同じようにコメントができます。

```swift
/* C style */
// C++ style
```

## 変数宣言

型名を省略することができます。

```swift
// 型を明示する
var double_var : Double = 42.42
double_var: Double = 42.420000000000002
// 型推論を用いる
var double_var_v2 = 42.42
double_var_v2: Double = 42.420000000000002
```

## 定数宣言

```swift
let pi:Double = 3.14
pi: Double = 3.1400000000000001
let pi_v2 = 3.14
pi_v2: Double = 3.1400000000000001
```

## 変数・定数展開

文字列リテラル中に`¥(expr)`を用いることで、変数・定数が展開される。

```swift
let name:String = "John"
name: String = "John"
let greeting:String = "Hello, \(name)!"
greeting: String = "Hello, John!"
```

## 辞書・連想配列・ハッシュ・レコード

```swift
var nature_constants : Dictionary = [
  "pi" : 3.14, 
  "e"  : 2.71
]
nature_constants: [String : Double] = 2 key/value pairs {
  [0] = {
    key = "e"
    value = 2.71
  }
  [1] = {
    key = "pi"
    value = 3.1400000000000001
  }
}
nature_constants["pi"]
$R1: Double? = 3.1400000000000001
nature_constants["the answer to the ultimate question of life, the universe, and everything"] = 42
nature_constants["the answer to the ultimate question of life, the universe, and everything"]
$R0: Double? = 42
```

辞書の列挙には、`for (key, value) in dict { ... }`を用います。

```swift
for (name, number) in nature_constants {
  println("\(name) : \(number)")
}
the answer to the ultimate question of life, the universe, and everything : 42.0
e : 2.71
pi : 3.14
```

## 列挙型



## クラス

## 構造体

# 参考文献

* [Swift - Overview](https://developer.apple.com/swift/)
* [Swift - Resource](https://developer.apple.com/swift/resources/)
* [Swift - Blog](https://developer.apple.com/swift/blog/)
* [The Swift Programming Language](https://developer.apple.com/library/prerelease/ios/documentation/Swift/Conceptual/Swift_Programming_Language/index.html#//apple_ref/doc/uid/TP40014097-CH3-ID0)
* [Swift Standard Library Reference](https://developer.apple.com/library/prerelease/ios/documentation/General/Reference/SwiftStandardLibraryReference/index.html#//apple_ref/doc/uid/TP40014608)
* [Start Developing iOS Apps](https://developer.apple.com/library/prerelease/ios/referencelibrary/GettingStarted/DevelopiOSAppsSwift/)
* [LearnSwift.tips](http://www.learnswift.tips/)
* [7 Best Free Swift Tutorials for Apple’s Newest Language](http://www.skilledup.com/articles/6-best-free-swift-tutorials-programming-new-language)
* [Swift Tutorials - http://jamesonquave.com/](http://jamesonquave.com/blog/tutorials/)
* [Swift Tutorial: Building an iOS application](https://www.airpair.com/swift/building-swift-app-tutorial)
* [Swift日本語チュートリアル ~ 前編](http://xavier.hateblo.jp/entry/2014/06/12/223346)
* [Swift日本語チュートリアル ~ 後編](http://xavier.hateblo.jp/entry/2014/06/14/201418)