# Iyokan

## テスト

Rubyを入れた状態で`test.rb`を動かす。とりあえず手短に平文実装とTFHEpp実装とcuFHE実装が正しく動くかを調べるときは次の通り。
```sh
$ ruby test.rb build/bin fast
```
`build/bin`はIyokanをビルドしてできた`bin`ディレクトリへのパスに適宜変える。`fast`は他に`plain`・`tfhe`・`cufhe`が指定できる。各々の意味は次の通り。
- `plain`: 平文実装に関するテストを全部回す
- `tfhe`: TFHEpp実装に関するテストを全部回す
- `cufhe`: cuFHE実装に関するテストを全部回す
- 他に、個々のテストの名前（`cufhe-cahp-ruby-09`のようなもの）を指定するとそのテストだけが回る。

どのテストが実行されるかは、`test.rb`を実行して出力される最初のログに次のように記載される。
```
[1 TESTS SELECTED ([:"cufhe-cahp-ruby-09"])] cufhe-cahp-ruby-09
```

複数枚GPUを使用する場合は次のように`--iyokan-arg="--gpu_num=2"`をつける。
```sh
$ ruby test.rb --iyokan-arg="--gpu_num=2" build/bin cufhe
```

複数回テストを実行する場合は`--repeat`オプションを使う
```sh
$ ruby test.rb --repeat=2 build/bin cufhe
```

このテストスクリプトはkvspのリリースに対しても簡易的に使える。その場合は次のようにkvspリリースの`bin`ディレクトリを指定する。また`--skip-preface`を指定して、存在しない`test0`のテストをスキップする。
```sh
$ ruby test.rb --skip-preface /path/to/kvsp_release/bin cufhe
```
