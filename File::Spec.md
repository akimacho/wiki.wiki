# File::Spec

OSのパス表現の差を吸収する。

https://metacpan.org/pod/File::Spec

## catfile

```perl
# OSに合わせたパスを取得する
my $path = File::Spec->catfile('hoge', 'foo', 'bar');#=> hoge/foo/bar
```

## rel2abs

```perl
# 絶対パスを取得する
my $path = File::Spec::->rel2abs('hoge');#=> /Users/me/hoge
```