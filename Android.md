# Activity

UIを提供し、ユーザの操作に応答するオブジェクト。

アクティビティが**インテント**を使って、他のアクティビティを呼び出す。

* Activity ... 全画面
* Fragment ... 部分画面

Activityはスタック方式で管理される

# TextView

画面にテキストを表示するウィジェットの一つ。

# stri.xml

文字列リソースと呼ばれるXML形式のファイル。

# View

android.view.View

# Canvas

The Canvas class holds the "draw" calls. To draw something, you need 4 basic components: A Bitmap to hold the pixels, a Canvas to host the draw calls (writing into the bitmap), a drawing primitive (e.g. Rect, Path, text, Bitmap), and a paint (to describe the colors and styles for the drawing).

# Color

The Color class defines methods for creating and converting color ints.

# AppCompatActivity

Base class for activities that use the support library action bar features.

# Activityクラス

基本機能を持ち、1つの画面を表すクラス。

1. Activityの生成
1. OnCreate()
1. OnResume()// 再表示されるとき
1. 実行中
1. OnPause()// バックグラウンドになるとき
1. Activityの終了

# アニメーションの方法

* Tween ... ひとつの画像そのものを変化させる
* Frame ... 複数の画像を順番に表示する

|クラス名|概要|
|:-:|:-:|
|AlphaAnimation|透明度を変更する|
|RotateAnimation|回転する|
|ScaleAnimation|拡大・縮小する|
|TranslateAnimation|移動・変形を行う|
|AnimationSet|複数のアニメーションを合成する|

# Android Studio

## ショートカット一覧

http://qiita.com/Tazake/items/5c725a8b68d13271d43d

* import文の最適化 ... Option + Command + O
* オーバーライドするメソッドの表示 ... control(⌃) + o

# 参考文献

* アプリを作ろうAndroid入門
* 