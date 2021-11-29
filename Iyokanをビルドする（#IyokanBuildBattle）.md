## ビルドに必要なもの

以下はすべてUbuntu 20.04 LTSの場合を仮定している。

- GCC (>=10) or Clang (>=10)

GPUサポートを有効化する場合は、以下も必要。
- GCC 9
- CUDA 11.1

## ケース別ビルドオプション

### GPUサポートあり
### GPUサポートなし

## ビルドオプション一覧

（あとで書く）

## FAQ

あとで以下の内容をまとめる。
- ビルドがcuFHE/TFHEppのギリシア文字で落ちる
  - GCC 10以上、あるいはClang 10以上を使う
- ビルドがcuFHEで落ちる
  - `DCMAKE_CUDA_HOST_COMPILER`の設定
- 実行するとcuFHEのランタイムエラーで落ちる
  - cuFHEの`arch=`をいじる
- CMakeがCUDAを見つけられない
  - 最新版のCMakeを使う

