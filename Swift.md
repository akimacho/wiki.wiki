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

## 制御構造

### if

```swift
if condition1 {
  // ...
} else if condition2 {
  // ...
} else {
  // ...
}
```

### switch

```swift
switch expr {
case pat1:
  // ...
  // break文はいらない
case pat2:
  // ...
case pat3 where condtion:
  // where conditionでパターンに制限を加える
  // ...
default:
  // ...
}
```

### for / for-in文

```swift
// C-style loop statement
for var i = 1; i <= 50; i++ {
    if i % 3 == 0 && i % 5 == 0 {
        println("fizzbuzz")
    } else if i % 3 == 0 {
        println("fizz")
    } else if i % 5 == 0 {
        println("buzz")
    } else {
        println("\(i)")
    }
}
```

```swift
// using iterator
for i in 1...50 {
    if i % 3 == 0 && i % 5 == 0 {
        println("fizzbuzz")
    } else if i % 3 == 0 {
        println("fizz")
    } else if i % 5 == 0 {
        println("buzz")
    } else {
        println("\(i)")
    }
}
```

### while

```swift
// while statement
var i:Int = 1;
while i <= 50 {
    if i % 3 == 0 && i % 5 == 0 {
        println("fizzbuzz")
    } else if i % 3 == 0 {
        println("fizz")
    } else if i % 5 == 0 {
        println("buzz")
    } else {
        println("\(i)")
    }
    i++
}
```

### do-while

```swift
var i:Int = 1;
do {
    if i % 3 == 0 && i % 5 == 0 {
        println("fizzbuzz")
    } else if i % 3 == 0 {
        println("fizz")
    } else if i % 5 == 0 {
        println("buzz")
    } else {
        println("\(i)")
    }
    i++
} while i <= 50
```

## プリミティブなデータ型

* Bool
* Int,Int8,Int16,Int32,Int64
* UInt,UInt8,UInt16,UInt32,UInt64
* Float
* Double
* Any
* String
* Character
* Array
* Dictionay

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
let 定数名: 型 = 式
var 変数名: 型 = 式
```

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

## 文字列

文字列に対して、`+`演算子や`+=`演算子を利用することができる

```swift
"abc" + "efg"
$R1: String = "abcefg"
let first_name = "takuya"
let last_name = "kimura"
var name = ""
name += first_name + " " + last_name
R3: String = "takuya kimura"
count(name)
$R4: Int = 13
```

## 配列

```swift
// String型配列を宣言する
var arrayOfStrings : [String]
repl.swift:15:1: error: variables currently must have an initial value when entered at the top level of the REPL
// 初期化は必須とのこと
var arrayOfLangs : [String] = ["c", "perl", "swift", "ocaml"]
// array.countで要素数を取得することができる
arrayOfLangs.count
$R0: Int = 4
arrayOfLangs: [String] = 4 values {
  [0] = "c"
  [1] = "perl"
  [2] = "swift"
  [3] = "ocaml"
}
var arrayOfLangs_v2 : [String] = ["c++", "ruby", "python", "haskell", "lisp"]
arrayOfLangs_v2: [String] = 5 values {
  [0] = "c++"
  [1] = "ruby"
  [2] = "python"
  [3] = "haskell"
  [4] = "lisp"
}
// 要素の参照
arrayOfLangs[2]
$R2: String = "swift"
// 要素の追加
arrayOfLangs.append("golang")
$R3: [String] = 5 values {
  [0] = "c"
  [1] = "perl"
  [2] = "swift"
  [3] = "ocaml"
  [4] = "golang"
}
// 配列の結合
arrayOfLangs + arrayOfLangs_v2
$R4: [String] = 10 values {
  [0] = "c"
  [1] = "perl"
  [2] = "swift"
  [3] = "ocaml"
  [4] = "golang"
  [5] = "c++"
  [6] = "ruby"
  [7] = "python"
  [8] = "haskell"
  [9] = "lisp"
}
```

```swift
// Int型の空の配列を宣言する
var arrayOfInts = [Int]()
arrayOfInts: [Int] = 0 values
// array.isEmptyで配列が空か否か調べることができる。
arrayOfInts.isEmpty
$R5: Bool = true
// 配列リテラル
[1, 1, 2, 3, 5]
$R1: [Int] = 5 values {
  [0] = 1
  [1] = 1
  [2] = 2
  [3] = 3
  [4] = 5
}
```

```swift
var AAAarray = [String](count: 7, repeatedValue: "AAA")
AAAarray: [String] = 7 values {
  [0] = "AAA"
  [1] = "AAA"
  [2] = "AAA"
  [3] = "AAA"
  [4] = "AAA"
  [5] = "AAA"
  [6] = "AAA"
}
AAAarray[0...6]
$R8: ArraySlice<String> = 7 values {
  [0] = "AAA"
  [1] = "AAA"
  [2] = "AAA"
  [3] = "AAA"
  [4] = "AAA"
  [5] = "AAA"
  [6] = "AAA"
}
```

## 辞書・連想配列・ハッシュ・レコード

```swift
var nature_constants : Dictionary = [
  "pi" : 3.14, 
  "e"  : 2.71
]
var nature_constants = [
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

空の辞書を宣言する場合は、型を明示する。

```swift
var null_dictionary : [String : String] = [:]
null_dictionary: [String : String] = 0 key/value pairs

var null_dictionary = [:]
repl.swift:1:23: error: '_' is not convertible to 'DictionaryLiteralConvertible'
var null_dictionary = [:]
                      ^~~
repl.swift:1:23: error: type of expression is ambiguous without more context
var null_dictionary = [:]
```

## 複合型

* 名前付き型(named type) ... クラス、構造体、プロトコル
* 複合型(compond type) ... タプル型、関数型

## タプル型

`(type1, type2, ...)`の形式で定義する。

```swift
let errorStatus: (Int, String) = (404, "Not Found")
// or
let errorStatus : (404, "Not Found")
errorStatus: (Int, String) = {
  0 = 404
  1 = "Not Found"
}
```

タプルの分解

`_`で値を無視することができる。

```swift
let (code, msg) = errorStatus
code: Int = 404
msg: String = "Not Found"
```

タプルの各要素に名前をつけることができる。

```swift
let okStatus = (code: 200, message: "OK")
okStatus: (code: Int, message: String) = {
  code = 200
  message = "OK"
}
okStatus.code
$R5: Int = 200
// or
okStatus.0
$R7: Int = 200
```

変数および定数は1個以上の要素を持つタプルと考えられる。

```swift
let foo = "I'm foo"
foo.0
$R8: String = "I'm foo"
foo.1
repl.swift:22:1: error: 'String' does not have a member named '1'
```

## Optional型

変数および定数にnilを代入することが禁止されている。nilを代入可能にしたい場合は、Optionnal型を用いる。

```swift
var msg: String  = nil
repl.swift:16:19: error: type 'String' does not conform to protocol 'NilLiteralConvertible'
// String型は、'NilLiteralConvertible'プロトコルに従いません
var msg: String = nil
                  ^
var msg: String? = nil
msg: String? = nil
// or
var msg: Optional<String> = nil
msg: String? = nil
```

## 関数型

`argument_types -> types_of_return_value`で表される。

関数の定義は、`func`を用いる。引数は**値渡し**しかない。

```swift
func greet(name: String, hour: Int) -> String {
  if 4 <= hour && hour < 12 {
    return "Good morning, \(name)!"
  } else if 12 <= hour && hour < 20 {
    return "Good afternoon, \(name)!"
  } else if 20 <= hour && hour <= 24
         || 0 <= hour && hour < 4 {
    return "Good evening, \(name)!"
  } else {
    return "Good bye, \(name)!"
  }
}
$R0: (String, Int) -> String = ($__lldb_expr2`__lldb_expr_1.greet (Swift.String, Swift.Int) -> Swift.String at repl.swift:1)
greet("John", 7)
$R0: String = "Good morning, John!"
greet("Anna", 12)
$R1: String = "Good afternoon, Anna!"
greet("Ken", 20)
$R2: String = "Good evening, Ken!"
greet("Aki", 3)
$R0: String = "Good evening, Aki!"
greet("Godzilla", -1)
$R1: String = "Good bye, Godzilla!"
```

```swift
let greeting : (String, Int) -> String = greet
greeting: (String, Int) -> String = ($__lldb_expr2`__lldb_expr_1.greet (Swift.String, Swift.Int) -> Swift.String at repl.swift:1)
greeting("Amy", 13)
$R2: String = "Good afternoon, Amy!"
```

関数の引数はデフォルトでは定数なので、関数内で値を変更する場合は仮引数の宣言時に`var`を付加する。

```swift
func greet(var name: String, hour: Int) -> String {
  if name == "Godzilla" {
    name = "Mothra"
  }
  if 4 <= hour && hour < 12 {
    return "Good morning, \(name)!"
  } else if 12 <= hour && hour < 20 {
    return "Good afternoon, \(name)!"
  } else if 20 <= hour && hour <= 24
         || 0 <= hour && hour < 4 {
    return "Good evening, \(name)!"
  } else {
    return "Good bye, \(name)!"
  }
}
greet
$R0: (String, Int) -> String = ($__lldb_expr3`__lldb_expr_2.greet (Swift.String, Swift.Int) -> Swift.String at repl.swift:1)
greet("Godzilla", -1)
$R1: String = "Good bye, Mothra!"
```

### 関数のネスト

関数の中で関数を定義することができる。

```swift
func greet(var name: String, hour: Int) -> String {
    if name == "Godzilla" {
        name = "Mothra"
    }
    func checkGreetMsg(hour: Int) -> String {
        if 4 <= hour && hour < 12 {
            return "Good morning"
        } else if 12 <= hour && hour < 20 {
            return "Good afternoon"
        } else if 20 <= hour && hour <= 24
            || 0 <= hour && hour < 4 {
                return "Good evening"
        } else {
            return "Good bye"
        }
    }
    let greetMsg = checkGreetMsg(hour)
    return greetMsg + ", \(name)"
}
greet("John", 18)
greet("Anna", 0)
```

### 外部引数名・名前付き引数

Perlのハッシュリファレンス渡しみたいなのが可能になる。
関数に引数を渡す際に、順序に依存しなくなるので便利。

```swift
func greet(#name: String, #hour: Int) -> String {
    if 4 <= hour && hour < 12 {
        return "Good morning, \(name)!"
    } else if 12 <= hour && hour < 20 {
        return "Good afternoon, \(name)!"
    } else if 20 <= hour && hour <= 24
        || 0 <= hour && hour < 4 {
            return "Good evening, \(name)!"
    } else {
        return "Good bye, \(name)!"
    }
}
greet(name: "John", hour: 18)
$R0: String = "Good afternoon, John!"
```

### 可変長引数

引数を`(type1, type2...)`のようにする。`type2...`の部分は配列となる。

```swift
// minInt : 最小値を探索する
// Int -> Int ... -> Int
func minInt(first: Int, rest: Int...) -> Int {
    var min = first
    // restは配列として扱われる
    for num in rest {
        if num < min {
            min = num
        }
    }
    return min
}
$R0: (Int, Int...) -> Int = ($__lldb_expr4`__lldb_expr_3.minInt (Swift.Int, Swift.Array<Swift.Int>...) -> Swift.Int at repl.swift:1)
minInt(7, 3, 5, 9, 2)
$R1: Int = 2
```

### デフォルト引数

```swift
func greet(name: String = "John", hour: Int) -> String {
    if 4 <= hour && hour < 12 {
        return "Good morning, \(name)!"
    } else if 12 <= hour && hour < 20 {
        return "Good afternoon, \(name)!"
    } else if 20 <= hour && hour <= 24
        || 0 <= hour && hour < 4 {
            return "Good evening, \(name)!"
    } else {
        return "Good bye, \(name)!"
    }
}
$R0: (name: String, Int) -> String = ($__lldb_expr2`__lldb_expr_1.greet (name : Swift.String, Swift.Int) -> Swift.String at repl.swift:1)
greet(23)
$R1: String = "Good evening, John!"
// デフォルト引数は、自動的に名前付き引数になる
greet(name: "Anna", 23)
$R2: String = "Good evening, Anna!"
// 変数名を指定しないと...
greet("Anna", 23)
// 引数のラベルを見つかりません
repl.swift:15:6: error: missing argument label 'name:' in call
greet("Anna", 23)
     ^
      name:
greet(name: "Anna", 23)
$R2: String = "Good evening, Anna!"
```

### in-out引数

仮引数に`inout`を付加することで、**call-by-value-result**が可能になる。なお、実引数には`&`を付加する。

```swift
// bubbleSort
// バブルソートによりInt型配列を昇順に整列する
// [Int] -> ()
func bubbleSort(inout arr: [Int]) {
    func swap(inout x: Int, inout y: Int) {
        let tmp = x
        x = y
        y = tmp
    }
    let size: Int = arr.count
    for var i = 0; i < size - 1; i++ {
        for var j = size - 1; j > i; j-- {
            if arr[j - 1] > arr[j] {
                swap(&arr[j - 1], &arr[j])
            }
        }
    }
}

bubbleSort
$R0: inout [Int] -> () = ($__lldb_expr2`__lldb_expr_1.bubbleSort (inout Swift.Array<Swift.Int>) -> () at repl.swift:1)

var myArr: [Int] = [9, 4, 6, 2, 1, 8, 0, 3, 7, 5]
myArr: [Int] = 10 values {
  [0] = 9
  [1] = 4
  [2] = 6
  [3] = 2
  [4] = 1
  [5] = 8
  [6] = 0
  [7] = 3
  [8] = 7
  [9] = 5
}

bubbleSort(&myArr)

myArr
$R1: [Int] = 10 values {
  [0] = 0
  [1] = 1
  [2] = 2
  [3] = 3
  [4] = 4
  [5] = 5
  [6] = 6
  [7] = 7
  [8] = 8
  [9] = 9
}
```

### クロージャ

クロージャとは、コードブロック`{}`を指す。以下の要素が必要となる。

* 引数
* 戻り値
* 本体の処理の間に`in`

型推論を用いてコードを簡略化することができるが、IDEの恩恵が受けにくいのではないか。

map()を使った例

```swift
let ArrLangs = ["c", "perl", "swift", "haskell"]
ArrLangs: [String] = 4 values {
  [0] = "c"
  [1] = "perl"
  [2] = "swift"
  [3] = "haskell"
}
ArrLangs.map({
    (str: String) -> String in
    return str.uppercaseString
})
$R2: [String] = 4 values {
  [0] = "C"
  [1] = "PERL"
  [2] = "SWIFT"
  [3] = "HASKELL"
}
ArrLangs.map({
    str in
    return str.uppercaseString
})
$R3: [String] = 4 values {
  [0] = "C"
  [1] = "PERL"
  [2] = "SWIFT"
  [3] = "HASKELL"
}
ArrLangs.map{$0.uppercaseString}
$R6: [String] = 4 values {
  [0] = "C"
  [1] = "PERL"
  [2] = "SWIFT"
  [3] = "HASKELL"
}
```

sorted()を使った例

sorted()は

* 第1引数 ... 配列
* 第2引数 ... Bool型を返す関数 or クロージャ

```swift
var myArr: [Int] = [9, 4, 6, 2, 1, 8, 0, 3, 7, 5]
sorted(myArr, {
    (x:Int, y:Int) -> Bool in
    return x < y// 昇順
})
$R1: [Int] = 10 values {
  [0] = 0
  [1] = 1
  [2] = 2
  [3] = 3
  [4] = 4
  [5] = 5
  [6] = 6
  [7] = 7
  [8] = 8
  [9] = 9
}
```

---

## 型エイリアス

`typealias`により別名の型を定義することができる。

```swift
typealias new_type = old_type
```

---

## 列挙型・enum

共通する値の共通の型を定義する。列挙型は第一級の型。

```swift
// Janken
// じゃんけんを表す列挙型
enum Janken {
    case Paper
    case Rock
    case Scissors
}

let jjj: Janken = Janken.Scissors
jjj: Janken = Scissors

// toWinJanken
// 与えられたアイテムに対して勝つアイテムを返す
// Janken -> janken?
func toWinJanken(j: Janken) -> Janken? {
    switch j {
    case .Paper:    return Janken.Scissors
    case .Rock:     return Janken.Paper
    case .Scissors: return Janken.Rock
    default:        return nil
    }
}
Janken -> Janken? = ($__lldb_expr36`__lldb_expr_35.toWinJanken (__lldb_expr_22.Janken) -> Swift.Optional<__lldb_expr_22.Janken> at repl.swift:33)

toWinJanken(jjj)
$R7: Janken? = Rock

// isDraw
// 与えられた２つの手に対して、あいこか否かの判定する
// Janken -> Janken -> Bool
func isDraw(j1: Janken, j2: Janken) -> Bool {
    return j1 == j2
}
$R0: (Janken, Janken) -> Bool = ($__lldb_expr7`__lldb_expr_6.isDraw (__lldb_expr_2.Janken, __lldb_expr_2.Janken) -> Swift.Bool at repl.swift:14)

// Result
// 勝敗を表す列挙型
enum Result {
    case Win
    case Lose
    case Draw
}
// jankenBattle
// 与えられた2つの手に対して、勝敗を判定する
// Janken -> Janken -> Result
func jankenBattle(myHand: Janken, enemy: Janken) -> Result {
    if toWinJanken(enemy) == myHand {
        return Result.Win
    } else if isDraw(myHand, enemy) {
        return Result.Draw
    } else {
        return Result.Lose
    }
}

toWinJanken
$R0: Janken -> Janken? = ($__lldb_expr2`__lldb_expr_1.toWinJanken (__lldb_expr_1.Janken) -> Swift.Optional<__lldb_expr_1.Janken> at repl.swift:19)

jankenBattle(Janken.Rock, Janken.Scissors)
$R1: Result = Win
```

---

## クラス

> クラスは参照型/ reference typeで、アサインされる時には参照ポインタが渡される。 

[Swift - Wikipedia](https://ja.wikipedia.org/wiki/Swift_(%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%E8%A8%80%E8%AA%9E)#.E3.82.AF.E3.83.A9.E3.82.B9.E3.81.A8.E6.A7.8B.E9.80.A0.E4.BD.93_.2Fclass_struct)

PerlのMo(u|o)seにおけるlazy_buildっぽいのがあって便利そうだ

```swift
class calssName {
  // implementations ...
}
```

## 構造体

> 構造体は値型/ value typeでletやvarでアサインされる時にコピーされる。これに属する物としては、 String　Array Dictionary が有る。

---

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