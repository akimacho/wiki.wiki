# Mouse

https://metacpan.org/pod/Mouse

## Mouse#has

オブジェクトのプロパティの設定

### is => ro | rw | bare

プロパティが書込み可能か，読込み専用か指定する

### isa => TypeName | ClassName

プロパティの型を設定する

### required => Bool

プロパティが必須かどうか指定する

### default => Value | CodeRef

プロパティの初期値を設定する

### lazy => Bool

属性が使用させるときに初期化を実行する

### lazy_build => Bool

## Mouse#extends

クラスの継承

```perl
package Point3D;
use Mouse;
extends 'Point';
```

## Mouse#override

元の関数を書換える

