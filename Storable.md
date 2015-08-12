```perl
use strict;
use warnings;
use utf8;
use Storable qw(freeze thaw);
my $const_numbers = {
    pi  => 3.14159265358, 
    e   => 2.71828182846, 
};
my $serialized = freeze($const_numbers);
my $clone = thaw($serialized);
```

## freeze

シリアライズする

## thaw

解凍する。

# 参考

* [Storable - metacpan](https://metacpan.org/pod/Storable)