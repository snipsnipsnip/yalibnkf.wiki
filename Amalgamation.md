[[Branches]]のとおり、masterには[yalibnkf_amalgamated.c][1]という自動生成されたファイルを置いています。

これは、[clib](https://github.com/clibs/clib)というC言語用のパッケージマネージャでの扱いを単純にするためです([mattn さんの紹介記事](http://mattn.kaoriya.net/software/lang/c/20140627222830.htm))。

clibはフラットにファイルを取り込んでしまうため、`#include "nkf/nkf.c"`のようなディレクトリを使った構成ができません。かといってこのためだけにユーザにビルド手順を複雑化させてもらいたくありません。

そのため、[amalgamator][3]という部分的に`#include`だけを実行するプリプロセッサもどきを作りました。あらかじめこれを実行しておけば、Cファイルは1つだけですみます。

アマルガメーション(amalgamation, 合金化)の語は[SQLiteの配布形態の用語](http://www.sqlite.org/amalgamation.html)を借りました。

これによって、yalibnkfは以下の3つの手順だけで利用できるようになっています。

+ [`yalibnkf.h`][4]と[`yalibnkf_amalgamated.c`][1]をソースツリーに取り込む
+ [`yalibnkf.h`][4]に`INCLUDE`パスを通す
+ [`yalibnkf_amalgamated.c`][1]をコンパイル対象に含める

[1]: https://github.com/snipsnipsnip/yalibnkf/blob/master/yalibnkf_amalgamated.c
[2]: https://github.com/snipsnipsnip/yalibnkf/blob/master/yalibnkf.c
[3]: https://github.com/snipsnipsnip/yalibnkf/blob/master/tools/amalgamator.py
[4]: https://github.com/snipsnipsnip/yalibnkf/blob/master/yalibnkf.h