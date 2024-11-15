* PerlのDBIモジュールがない
```
$ a.install libdbi-perl
```

* 環境変数`HOSTNAME`が設定されていない
```
$ export HOSTNAME=$HOST
```
or
```
$ export HOSTNAME=$(hostname)
```