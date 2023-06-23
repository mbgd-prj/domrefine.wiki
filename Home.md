merge_stepwiseの並列化のアイディア
* アラインメントの取り直しが発生したときに、それをジョブとして投げる.
* そして先のstepに進む.
* 次の問題が、計算中の問題に依存するかを確認する.
  * 依存しなければ、次の問題を解く.
  * 依存していたら、フリーズして、必要なジョブが終わるのを待つ.
    * 必要なジョブが終わったら、問題を解く.

## 実行例

### バージョンの確認
https://github.com/mbgd-prj/domrefine/releases で最新のバージョンを確認する。

### インストール
特定のバージョンをインストールする場合：
```
$ cd /home/chiba/work/mbgd/
$ curl -LO https://github.com/mbgd-prj/domrefine/archive/refs/tags/v1.9.0.tar.gz
$ tar zxvf v1.9.0.tar.gz
```
* この場合、エントリーポイントとなるスクリプトは、`/home/chiba/work/mbgd/domrefine-1.9.0/domrefine` です。

### 実行
```
$ cd /home/chiba/work/mbgd/

# Prepare input
$ ln -s /db/project/MBGD/database.work/pangenome/mbgd_2022-01/species_big

# Make working directory
$ mkdir species_big_tax1280
$ cd species_big_tax1280

$ ~/work/mbgd/domrefine-1.9.0/domrefine -c /scratch/chiba/cache -p famsa -n 100 -Q local -BatONsR -I ../species_big/tax1280.diamond.hom -P ../species_big/tax1280.preclust ../species_big/tax1280.diamond.o0x ~/work/mbgd/species_big/tax1280_cdhit_98as98.fa &
```

投げた各ジョブの中からもデータファイルを見に行ったりするため、絶対パス指定しないとエラーになる箇所があります。
上の例だと、~/work/mbgd/species_big/tax1280_cdhit_98as98.fa と指定しています。

domrefineスクリプトへのパスも、やりようによってはややこしくもなってしまうのですが、
上の例では、単純にプログラム一式をダウンロード・解凍した場所を絶対パスで指定しています。
このトップレベルスクリプト中で、~/work/mbgd/domrefine-1.9.0/domrefine/ 以下の bin/ や lib/ などにパスを通してからいろいろな子プロセスを起動する流れになっています。

入力ファイルとして ../species_big/tax1280.diamond.o0x を指定しています。（これは相対パスでも動いてくれます.最初に中身をコピーしてカレントに置くため.)
o0かo11かdclstか等、suffixを見てフォーマットを判断しようとしますが、o0xは知らないので、デフォルトのo0として判断されます。

* `[-c /scratch/chiba/cache]` を省略すると、デフォルトで、作業ディレクトリ (上の例では ~/work/mbgd/species_big/cache/) にキャッシュが保存されます。
上の例だと cache/ は500MB程度でしたが、対象生物種セットによってはTBレベルになることもあり、このところなるべく /scratch/ 以下を使うようにしていました。

* `-p famsa` でFAMSAが使われます。デフォルトではClustal Omegaです。

* `[-q small]` はここでは指定していませんが、-q medium 等とすればキューを指定できます。指定しないと smallに入ります。

* `[-n 100]` のところの数字を変えると、使うキューの数の上限が変わります。この数を上回らないように、実行ユーザーが使用中のキューをqstatで監視します。
なので、ユーザーが別のことで100以上のジョブを持っている場合でも、投げずに待機することになります。デフォルトも100になっており、省略可です。

* `[-Q smbl]`は、-q と似ていますが、mergeの最後の処理を走らせるための、専用のキューを指定します。デフォルトでsmplです。これがなかなか実行に移らないことがあったので、
特別に -Q local というのを設けました。これは、mergeの最後の処理を、キューに投げずに、今いるマシン (bias5-db 等) で実行するということです。
MBGD standard tableとかでなければ、mergeの最後の処理が何百GBも使うようなことはないと思いますが、いちおう注意は必要だと思うので、デフォルトは-Q localにはしていません。
大きなキューに入ってくれなくて、データのサイズも小さいとき、確認をしたいときに -Q local を指定したりしています。

* `-B`は、FASTAファイルから必要な配列セットを抽出する際に、`blastcmd`を使うオプションです。

## Discussion
* ガイドツリーに従って、下からDSPスコアを確認していくと、どこまでをサブグループにするかが、見えてこないか
  * thresholdをどこにするかという問題が出てきそう。マイナスでいいのか？マイナスになってしまうことは結構ある

* merge_divideのロジックは正しいか?
  * 分割パターンのコントラストについての計量化はどうしていたんだっけ
  * Species overlapも一応評価している。必要なんだっけ?

* アラインメントの高速化について
  * 境界領域のみのカラムを抜き出せばいいのでは
  * 境界から遠いところのアラインメントは変わらないので

* 最初のマージのステップにおいて、マージしすぎるきらいがある
  * 苦労して計算した割には、最後に得られるプロファイルが悪くなっているだけだったりする
  * クラスタのDSPスコアがある程度悪くなってきたら、それ以上マージしないようにするとかできないか

## Todo
* bin/dom_concat_domains をパイプラインの最初にかけるように、修正する

* merge_divideをスイッチで切れるようにしておく
  * 時間が掛からなくなるだろう
  * 結果は妥当なものになるのか?
  * この処理の意味が、ありそうなら良いが、なさそうであれば、いらない可能性もある。処理の前後を比較して、見てみないと分からない。=> COG03で見てみるか

* merge_divideのボトルネックはどこなのか?
  * reroot()だと思うのだが.
  * 対応策はあるか?
