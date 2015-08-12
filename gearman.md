## Gearman::Worker

Gearmanのジョブシステムのワーカクラス。Geamanサーバからジョブを受け取ったり、Gearmanサーバへジョブを提供したりする。

```perl
use Gearman::Worker;
my $worker = Gearman::Worker->new;
$worker->job_servers('127.0.0.1');
$worker->register_function(
  $funcname => $coderef
);
$worker->work while 1;
```

## Gearman::Client

```perl
use Gearman::Client;
my $client = Gearman::Client->new;
$client->job_servers('127.0.0.1');
# 一つのタスクを実行する
my $result_ref = $client->do_task("add", "1+2");
print "1 + 2 = ${$result_ref}", "\n";
# waiting on a set of tasks in parallel
# 並行してタスクのセットを待つ
my $taskset = $client->new_task_set;
$taskset->add_task( "add" => "1+2", {
   on_complete => sub { ... }
});
$taskset->add_task( "divide" => "5/0", {
   on_fail => sub { print "divide by zero error!\n"; },
});
$taskset->wait;
```

## Gearman::Task

===

http://www.songmu.jp/riji/entry/2014-06-07-gearman.html
http://www.slideshare.net/andy.sh/gearman-and-perl
http://techblog.karupas.org/entry/2014/07/31/220051
http://hirobanex.net/article/2012/03/1332719670
http://d.hatena.ne.jp/koba04/20110115/1295023838
http://blog.stanaka.org/entry/20091023/1256252946
http://www.ibm.com/developerworks/jp/opensource/library/os-gearman/

---

https://metacpan.org/pod/Gearman::Server
https://metacpan.org/pod/gearmand
https://metacpan.org/pod/Gearman::Client
https://metacpan.org/pod/Gearman::Worker
https://metacpan.org/pod/Gearman::Task
https://metacpan.org/pod/Gearman::Client::Async