## アクセス指定子

* public 無制限
* private クラス以外からのアクセスを制限する
* protected 派生クラス以外からのアクセスを制限する

### 継承でのアクセス制御

**アクセス制御は厳しくなる方向で制限される**

### 継承におけるコンストラクタとデストラクタの呼び出し順序

* コンストラクタ　スーパークラスから呼び出される
* デストラクタ サブクラスから呼び出される

### 継承におけるポインタ

スーパークラスのさすポインタは，そのサブクラスも指すことができる．

逆は無理．サブクラスはスーパークラスよりもポインタで指せる範囲が広いから．

---

## 仮想関数

ポリモーフィズムが実現できる

```cpp
class SuperClass {
public:
  virtual void f() {return 0;};
};
class SubClass : public Base {
public:
  virtual void f() {return 1;};
};
int main(void)
{
  SuperClass *superobj_p = new SuperClass;
  SuperClass *subobj_p = new SubClass;
  superobj_p->f();//=> 0
  subobj_p->f();//=> 1
  delete superobj_p;
  delete subobj_p;
  return 0;
}
```

## 仮想関数と抽象クラス

仮想関数を使ってJavaでいうインタフェースみたいなものが実現できる．

```cpp
// 図形クラス
class Figure {
public:
  virtual double calcArea() = 0;// 純粋仮想関数
};
// 長方形クラス
class Rectangle : public Figure {
private:
  double x;
  double y;
public:
  // 純粋仮想クラスを実装する
  virtual double calcArea() {
    return x * y;
  };
}
```

---

# テンプレート

汎用的な関数とクラスの記述が可能になる．1つのコードで様々なデータ型に対応できる．

## 汎用関数

```cpp
// 汎用関数の定義
template<class T>
T abs(T v)
{
　　return (v >= 0) ? v : -v;
}
// 汎用関数の呼出し
abs<int>(-7);//=> 7
abs<double>(-7.7);//=> 7.7
// 汎用関数呼出しの省略形
abs(-7.7);//=> 7.7
```

## 汎用クラス

```cpp
// 汎用クラスの定義
template <calss type>
class class_name {
  // ...
};
// 汎用クラスのインスタンス生成
class_name<type> object;
```

```cpp
template<class X>
class MyStack {
private:
X *stack;
int index;
int size;
public:
// ...
};
```

# STL(Standard Template Library)

テンプレート機能を利用して実装されたC++の標準ライブラリ

* コンテナ
* アルゴリズム
* イテレータ

## vector

可変長配列

http://vivi.dyndns.org/tech/cpp/vector.html

## list

双方向線形リスト

http://vivi.dyndns.org/tech/cpp/list.html

## map

連想配列（ハッシュ）

http://vivi.dyndns.org/tech/cpp/map.html

---

# String

http://vivi.dyndns.org/tech/cpp/string.html

# 参考文献

http://vivi.dyndns.org/tech/cpp/cpp.html