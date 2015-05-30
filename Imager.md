# Imager

https://metacpan.org/pod/Imager

## 生成

```perl
my $img = Imager->new(file => $file)
  or die Imager->errstr;
```

## 画像サイズの取得

https://metacpan.org/pod/Imager::ImageTypes#getwidth

```perl
my ($w, $h) = ($img->getwidth, $img->getheight);
```

## ピクセルの取得

https://metacpan.org/pod/Imager::Draw#getpixel

```
my $pixel = $img->getpixel(x => $x, y => $y);
my ($r, $g, $b, $a) = $pixel->rgba;
```

# 参考

http://d.hatena.ne.jp/n80/20080415/1208265508
