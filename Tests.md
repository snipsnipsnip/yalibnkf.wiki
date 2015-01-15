[CMakeLists](https://github.com/snipsnipsnip/yalibnkf/blob/master/cmake/CMakeLists.txt)にあるとおり、[`yalibnkf_test_external`][1]と[`yalibnkf_test_internal`][2]の二種類テストがあります。どちらもテストデータはnkf本体と同じです。

[`external`][1]の方はただのnkf互換のコマンドラインツールで、単体ではテストは走りません。[perlスクリプト][3]が標準入出力経由でテストします。

[`internal`][2]は単純に固定データとしてプログラム内に埋め込んであるので、実行するだけで実行して結果が読めます。

[`external`][1]はnkf本体の[nkf本体のtest.pl](https://github.com/snipsnipsnip/yalibnkf/blob/master/nkf/test.pl)でテストすることもできます。なぜかWindowsだと途中でファイルのロックが刺さることが多かったので、回避のために[pipe_test.pl][3]を作りました。

C言語で読みやすくするため、テストデータは[一度変換する](https://github.com/snipsnipsnip/yalibnkf/blob/master/tools/convert_nkf_test.pl)ようにしています。変形が起こりそうで怪しい所ですが、テストスクリプトのテストスクリプトはまだ書いていません。

[1]: https://github.com/snipsnipsnip/yalibnkf/blob/master/test/test_external.cpp
[2]: https://github.com/snipsnipsnip/yalibnkf/blob/master/test/test_internal.cpp
[3]: https://github.com/snipsnipsnip/yalibnkf/blob/master/tools/pipe_test.pl