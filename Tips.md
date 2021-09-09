## Yosysが吐いたJSONが大きすぎる

jqの`-c`オプションを使って最小化できる。また、Iyokanが使用しないフィールドを適当にjqで削ると若干小さくなる。
例えば次の通り。

```shell
$ cat fat.json | jq -c 'del(..|.port_directions?) | del(..|.parameters?) | del(..|.attributes?) | del(..|.hide_name?)' > slim.json
```