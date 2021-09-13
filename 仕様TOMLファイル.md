### `[[file]]`: ファイル由来の回路

Yosysから出力されたJSONファイルを読み込むことができる。

```toml
[[file]]
type = "yosys-json"
path = "/path/to/yosys-output.json"
name = "回路の名前"
```

以前はYosysの出力を[Iyokan-L1](https://github.com/virtualsecureplatform/Iyokan-L1)に通して得られるJSONファイルを読み込む必要があった。
その場合はtypeに`"iyokanl1-json"`を指定する。現在はYosysの出力をそのまま読み込めるので、このtypeを使う積極的な理由は特に無い。

### `[[builtin]] type="rom"`: CMUX Memory ROM

```toml
[[builtin]]
type = "rom"
name = "名前"
in_addr_width = 7 # 入力アドレス幅
out_rdata_width = 32 # 出力データ幅（2のべき）
```

### `[[builtin]] type="rom-mux"`: ROM with HomMUX

```toml
[[builtin]]
type = "mux-rom"
name = "名前"
in_addr_width = 7 # 入力アドレス幅
out_rdata_width = 32 # 出力データ幅（2のべき）
```

### `[[builtin]] type="ram"`: CMUX Memory RAM

```toml
[[builtin]]
type = "ram"
name = "名前"
in_addr_width = 8 # 入力アドレス幅
in_wdata_width = 16 # 入力書込データ幅
out_rdata_width = 16 # 出力読み出しデータ幅
```

### `[[builtin]] type="ram-mux"`: RAM with HomMUX

```toml
[[builtin]]
type = "mux-ram"
name = "ram"
in_addr_width = 8 # 入力アドレス幅
in_wdata_width = 16 # 入力書込データ幅
out_rdata_width = 16 # 出力読み出しデータ幅
```

(入力アドレス幅, 出力データ幅)が(8, 8), (8, 16), (9, 16)の場合は
Yosysでコンパイルした回路が使用される。
それ以外の場合はIyokanが内部で合成したtreeが使用される。

### `[connect]`: 定義した回路を接続する

`A`という名前をつけた回路の`port_a`というポートを、
`B`という名前をつけた回路の`port_b`というポートに接続する場合

```toml
"A/port_a" = "B/port_b"
```

と書く。`port_a`と`port_b`が10bitある場合は

```toml
"A/port_a[0:9]" = "B/port_b[0:9]"
```

と書く。

ユーザーが与える入力、及びIyokanの出力に相当するポートは回路名を省略し、
その代わりに`@`をつける。例えば、ユーザーの入力として`A`という名前のポートが与えられ、
これを回路`core`の`in_A`に接続する場合

```toml
"core/in_A" = @A
```

と書く。あるいは、`core`の`out_A`を`A`という名前の出力としたい場合

```toml
"@A" = "core/out_A"
```

と書く。

特殊なポートとして`@reset`と`@finflag`がある。
`@reset`はリセット入力であり、例えば回路`core`の`io_reset`に接続する場合

```toml
"core/io_reset" = "@reset"
```

と書く。

`@finflag`は終了判定フラグ出力であり、例えば`core`の`io_finflag`に接続する場合

```toml
"@finflag" = "core/io_finflag"
```

と書く。plainモードの場合（かつサイクル数を指定していない場合）、`@finflag`が`true`になると自動的に処理を終了する。

ユーザーから渡される入力の内不要なものは`TOGND`を使って捨てる。
例えば`addr`という名前で16bit渡されるが上位7bitが不要な場合は、次のようになる（`test/test-ram-addr9bit.toml`）：

```toml
[[builtin]]
type = "ram"
name = "target"
in_addr_width = 9
in_wdata_width = 8
out_rdata_width = 8

[connect]
"target/wren" = "@wren"
"target/addr[0:8]" = "@addr[0:8]"
"target/wdata[0:7]" = "@wdata[0:7]"
"@rdata[0:7]" = "target/rdata[0:7]"

TOGND = ["@addr[9:15]"] # 上位6bitは使用しないので捨てる
```
