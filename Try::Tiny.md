https://metacpan.org/pod/Try::Tiny

```perl
#!/usr/bin/env perl
use strict;
use warnings;
use utf8;
use DDP {deparse => 1,};
use Try::Tiny;

# for Teng
use MyApp::DB::Schema;
use MyApp::DB;
use File::Spec;

my $database = File::Spec->catfile('db', 'app.db');
my $data_source = "dbi:SQLite:dbname=$database";
my $schema = MyApp::DB::Schema->instance;

my $db = MyApp::DB->new(
    connect_info => [
        $data_source, '', '', 
    ], 
    schema => $schema,
);

#p $db;

try {
my $row = $db->insert(
    'member', # テーブル名
    { id => 4, name => "Anna" },
);
} catch {
    die "insert error";# not $@
};



```