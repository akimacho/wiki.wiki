iOS向けの広告ネットワーク

## 広告収入の流れ

1. アプリに広告が表示されたり、表示された広告がクリックされたりすると、広告費に応じた報酬が支払われる。
1. 全報酬の70%が開発者に支払われる。

p.223

## 広告の表示方法

* バナー
* 全画面
* 長方形
* 動画

## 利用方法

事前にApple社とiAdを契約する。iTunes Connectを利用する。

https://developer.apple.com/jp/documentation/iTunesConnect_Guide.pdf

## サンプル

```swift
import UIKit
import iAd // for advertisement

class ViewController: UIViewController {

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view, typically from a nib.
        
        // バナー広告の表示の可否を制御するためのプロパティ
        self.canDisplayBannerAds = true
    }

    override func didReceiveMemoryWarning() {
        super.didReceiveMemoryWarning()
        // Dispose of any resources that can be recreated.
    }

}
```