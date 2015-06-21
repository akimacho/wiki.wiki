# Imager

https://metacpan.org/pod/Imager

## インスタンスの生成

```perl
my $img = Imager->new(file => $file)
  or die Imager->errstr;
```

## 画像サイズの取得

https://metacpan.org/pod/Imager::ImageTypes#getwidth

```perl
my ($w, $h) = ($img->getwidth, $img->getheight);
```

## ピクセル情報の取得

https://metacpan.org/pod/Imager::Draw#getpixel

```perl
my $pixel = $img->getpixel(x => $x, y => $y);
my ($r, $g, $b, $a) = $pixel->rgba;
```

## ピクセル情報の書き込み

https://metacpan.org/pod/Imager::Draw#setpixel

```perl
$img->setpixel(x=>$x, y=>$y, color=>$color);
```

$colorは、Imager::Colorのインスタンス。

https://metacpan.org/pod/Imager::Color

## 拡大・縮小

scalefactorで画像サイズの比率を指定できる

```perl
my $scaledown = $img->scale(
    scalefactor => 0.25,# 1/4に縮小
);
```

画像を比率に合わせる

```perl
my $scaled = $img->scale(
    xpixels => 150, 
    ypixels => 300,
    type => 'nonprop', 
    qtype => 'mixing',
);
```

## グレイスケールに変換する

http://imager.perl.org/docs/Imager/Cookbook.html#Convert_to_gray-scale


```perl
my $gray = $img->convert(
    preset => 'gray',
);
```

RGB値の平均値を取るのでもオーケー

# 参考

http://imager.perl.org/

http://d.hatena.ne.jp/n80/20080415/1208265508
