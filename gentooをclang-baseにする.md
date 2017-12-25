# gentooをclang baseにする

これは [Gentoo Advent Calendar 2017](https://adventar.org/calendars/2532#list-2017-12-16) の3日目のエントリーです。  
…って言いたいんですが、3日も遅刻してしまいました。  
(クリスマスも終わってるし… OTL)

gentoo linuxのデフォルトコンパイラといえばgccですが、こいつを[clang](http://clang.llvm.org/)にしてみたい。  
ということで、やってみたという話です。  
え？パッケージをclangでビルドするなら、もう[やり方](https://wiki.gentoo.org/wiki/Clang)が書かれてるだろ？  
なにを今更。  
  
はい、おっしゃるとおりです。
clangでビルドするだけなら、これだけで十分です。  

でも今回は、もう少しclangをビルドシステムにすることにこだわってみようという話です。  

## なんだかんだ言ってgcc依存  
（続く）