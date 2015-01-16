h3. ブランチの方針

ブランチ名 | 用途
----------|-----
[master](https://github.com/snipsnipsnip/yalibnkf/commits/master)<br>[![Build Status](https://travis-ci.org/snipsnipsnip/yalibnkf.svg?branch=master)](https://travis-ci.org/snipsnipsnip/yalibnkf) | (比較的)安定版。<br>clibでインポートできる [yalibnkf_amalgamated.c](https://github.com/snipsnipsnip/yalibnkf/blob/master/yalibnkf_amalgamated.c) があります。タグはこのファイルの更新時につけます。テストはだいたい通ります。
[devel](https://github.com/snipsnipsnip/yalibnkf/commits/devel)<br>[![Build Status](https://travis-ci.org/snipsnipsnip/yalibnkf.svg?branch=devel)](https://travis-ci.org/snipsnipsnip/yalibnkf) | 作業用。<br>yalibnkf_amalgamated.cは含みません。<br>masterとは独立していますが、masterをマージしても衝突は起きないはずです。<br>コンパイルが通るとは限りません。<br>non-fastforwardな更新がされることがあります。
