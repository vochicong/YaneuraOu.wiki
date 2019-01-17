## ビルドの仕方

1. [YaneuraOu NNUE-K-P-256-32-32用評価関数バイナリ nn.bin](https://github.com/yaneurao/YaneuraOu/releases/tag/20190115_k-p-256-32-32)から
`20190115_k-p-256-32-32.zip`と`Source code (zip)`をダウンロードする。
2. `Source code (zip)` を unzip
3. `source/nnue/nnue_architecture.h`の
#include "architectures/halfkp_256x2-32-32.h"
をコメントアウトして、代わりに
#include "architectures/k-p_256x2-32-32.h"
と書く。
4. `source/Makefile` で `YANEURAOU_EDITION = YANEURAOU_2018_TNK_ENGINE`を有効にする
5. `source` フォルダーで `make` 実行し、実行バイナリ `YaneuraOu-by-gcc` を作成
6. mkdir -p eval
7. `20190115_k-p-256-32-32.zip`に含まれる `nn.bin` を取り出して、 `eval` フォルダーに置く


## 参考

- [Computer Chess/Shogi links](https://dev.to/vochicong/computer-chessshogi-links-1cfg)
