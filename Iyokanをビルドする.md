## ビルドに必要なもの

- GCC (>=10) or Clang (>=10)
- CMake (>= 3.16)

GPUサポートを有効化する場合は、以下も必要。
- GCC 9
- CUDA (11.0 or 11.1)
  - CUDA 11.2以降はIyokanの動作速度が下がるため非推奨。

## ケース別ビルドオプション

以下はすべてUbuntu 20.04 LTSの場合を仮定している。

### GPUサポートあり

```shell
$ cmake \
    -DIYOKAN_ENABLE_CUDA=On \
    -DCMAKE_CUDA_COMPILER=/usr/local/cuda-11.0/bin/nvcc \
    -DCMAKE_CUDA_HOST_COMPILER=/usr/bin/gcc-9 \
    -DCMAKE_C_COMPILER=gcc-10 \
    -DCMAKE_CXX_COMPILER=g++-10 \
    ..
```

### GPUサポートなし

```shell
$ cmake \
    -DCMAKE_C_COMPILER=gcc-10 \
    -DCMAKE_CXX_COMPILER=g++-10 \
    ..
```

## ビルドオプション一覧

- `-DCMAKE_BUILD_TYPE=Release`
  - リリースビルドを行う。デフォルトは`Debug`
- `-DIYOKAN_80BIT_SECURITY=On`
  - 80-bit security parameterを使用する
- `-DIYOKAN_ENABLE_CUDA=On`
  - GPUサポートを有効化する

## ビルドオプションを確認する

Iyokanを実行すると、そのIyokanがビルドされた設定を確認できる。

```shell
$ build_rel/bin/iyokan
[2021-11-29 18:01:28.004] [iyokan] [info] Build config
[2021-11-29 18:01:28.004] [iyokan] [info] 	Type: Release
[2021-11-29 18:01:28.004] [iyokan] [info] 	Git revision: f167d43
[2021-11-29 18:01:28.004] [iyokan] [info] 	TFHE security parameter: 128bit
[2021-11-29 18:01:28.004] [iyokan] [info] 	GPU support: disabled
A subcommand is required
Run with --help for more information.
```

## FAQ

### ビルドがcuFHE/TFHEppのギリシア文字で落ちる

TFHEppで使用されている識別子にはギリシア文字が含まれているため、Unicode対応が十分ではないC++コンパイラではエラーになる。
具体的にはUbuntu 20.04 LTSのデフォルトであるGCC 9は対応していない。GCC 10またはClang 10以上を使用するとコンパイルできる。

### ビルドがcuFHEで落ちる

以下を確認する：
- `-DCMAKE_CUDA_HOST_COMPILER=/usr/bin/gcc-9`をつける

### 実行するとcuFHEのランタイムエラーで落ちる

cuFHEはデフォルトではNVIDIA A100用（`-arch=sm_80`）に[ビルドされる](https://github.com/virtualsecureplatform/cuFHE/blob/afbd970f37cb2f3d0b658b9dad50462dbfcb8114/CMakeLists.txt#L7)。
例えばNVIDIA V100を使用する場合、このままでは実行時エラーが発生する。[この記事](https://arnon.dk/matching-sm-architectures-arch-and-gencode-for-various-nvidia-cards/)などを参考に正しいものにセットしてビルドする必要がある。例えばNVIDIA V100であれば`-arch=sm_70`を設定する。

FIXME: [このパッチ](https://github.com/virtualsecureplatform/cuFHE/pull/22/commits/2e68d7f4d0b9d10b75b036b06718f70523a65f30)がcuFHEのupstreamでは取り込まれているので、Iyokan側のcuFHEを最新のものにすればV100, GTX 1660Ti, A100で動作するようなる。

### CMakeがCUDAを見つけられない

最新版のCMakeを使う。おそらく3.16以上が必須。

### nvcc関連で`gcc-9: fatal error: cannot execute ‘cc1plus’`と言われてビルドが通らない

g++-9 をインストールする。