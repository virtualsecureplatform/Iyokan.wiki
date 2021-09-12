## Yosysが吐いたJSONが大きすぎる

jqの`-c`オプションを使って最小化できる。また、Iyokanが使用しないフィールドを適当にjqで削ると若干小さくなる。
例えば次の通り。

```shell
$ cat fat.json | jq -c 'del(..|.port_directions?) | del(..|.parameters?) | del(..|.attributes?) | del(..|.hide_name?)' > slim.json
```

## ビルドオプションを確認する

`iyokan`を実行するとビルド設定が表示される。全く引数を与えない場合でも表示される。

```shell
$ build/bin/iyokan
[2021-09-12 09:13:15.599] [iyokan] [info] Build config
[2021-09-12 09:13:15.599] [iyokan] [info] 	Type: Release
[2021-09-12 09:13:15.599] [iyokan] [info] 	Git revision: f167d43
[2021-09-12 09:13:15.599] [iyokan] [info] 	TFHE security parameter: CGGI16 (80bit)
[2021-09-12 09:13:15.599] [iyokan] [info] 	GPU support: enabled
A subcommand is required
Run with --help for more information.
```