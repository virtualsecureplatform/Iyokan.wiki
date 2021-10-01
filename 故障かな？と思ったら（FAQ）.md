Frequently Asked Questions

## 入力が8bitまでしか読み込まれない

入力を指定するTOMLファイルの`bytes`に256以上の値を指定している可能性があります。`bytes`はバイト単位での指定のみを受け付けます。
最新のIyokan（コミット3d1d0c5以降）ではこの場合警告を表示します。

```toml
# bytes = [0x1234]   ## Wrong
bytes = [0x34, 0x12] ## Correct
```

## 回路が意図した挙動をしない

まず（Iyokanを使用せずに）回路シミュレータ上で正しく動作することを確認してください。次に、Iyokanのplainモードで正しく動作することを確認してください。
Iyokanのplainモードで動作するにも関わらずtfhe/cufheモードで動作しない場合はIyokanのバグである可能性が高いため、issueなどで報告してください。