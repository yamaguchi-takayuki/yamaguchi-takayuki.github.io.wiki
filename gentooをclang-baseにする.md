これは [Gentoo Advent Calendar 2017](https://adventar.org/calendars/2532#list-2017-12-16) の23日目のエントリーです。  
…って言いたいんですが、3日も遅刻してしまいました。  
(クリスマスも終わってるし… OTL)

gentoo linuxのデフォルトコンパイラといえばgccですが、こいつを[clang](http://clang.llvm.org/)にしてみたい。  
ということで、やってみたという話です。  
え？パッケージをclangでビルドするなら、もう[やり方](https://wiki.gentoo.org/wiki/Clang)が書かれてるだろ？  
なにを今更。  
  
はい、おっしゃるとおりです。
clangでビルドするだけなら、これだけで十分です。  

でも今回は、もう少しclangをビルドシステムにすることにこだわってみようという話です。  

# なんだかんだ言ってgcc依存  
clangをインストールした後、簡単なプログラムをコンパイルしたとします。  
```
localhost ~ # cat test.cpp 
#include <iostream>

int main(int argc, char** argv)
{
        std::cout << std::string("Hello World") << std::endl;
        return 0;
}
localhost ~ # clang++ -o test test.cpp 
localhost ~ # ./test 
Hello World
```
こいつをlddすると  
```
localhost ~ # ldd test
        linux-vdso.so.1 (0x00007ffcf3d6b000)
        libstdc++.so.6 => /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/libstdc++.so.6 (0x00007f6ed32c6000)
        libm.so.6 => /lib64/libm.so.6 (0x00007f6ed2faf000)
        libgcc_s.so.1 => /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/libgcc_s.so.1 (0x00007f6ed2d98000)
        libc.so.6 => /lib64/libc.so.6 (0x00007f6ed29e9000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f6ed36c7000)
```
libstdc++.so.6, libgcc_s.so.1をリンクしています(それぞれgccが提供する標準C++ライブラリとランタイムライブラリ)  
ということで、これらをリンクしないでコンパイルできるようにしましょう。  
# libc++
## インストール
ということで、libstdc++, libgccの代わりのライブラリ(libc++, libc++abi, libunwind)を入れましょう。  
といいたいところですが、今回はclangのインストール時に一緒にインストールしました  
```
localhost ~ # emerge -ptDvv clang

These are the packages that would be merged, in reverse order:

Calculating dependencies... done!
[nomerge       ] sys-devel/clang-5.0.0:5::gentoo  USE="static-analyzer -debug -default-compiler-rt -default-libcxx -doc {-test} -xml (-z3)" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" PYTHON_TARGETS="python2_7" 
[ebuild  N     ]  sys-devel/clang-runtime-5.0.0:5.0.0::gentoo  USE="compiler-rt openmp sanitize -libcxx" 0 KiB
[ebuild  N     ]   sys-libs/compiler-rt-5.0.0:5.0.0::gentoo  USE="clang {-test}" 1,473 KiB
[ebuild  N     ]    sys-devel/clang-5.0.0:5::gentoo  USE="static-analyzer -debug -default-compiler-rt -default-libcxx -doc {-test} -xml (-z3)" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" PYTHON_TARGETS="python2_7" 11,893 KiB
[ebuild  N     ]   sys-libs/libomp-5.0.0::gentoo  USE="-hwloc -ompt {-test}" 2,026 KiB
[ebuild  N     ]   sys-libs/compiler-rt-sanitizers-5.0.0:5.0.0::gentoo  USE="{-test}" 0 KiB
[ebuild  N     ]    sys-devel/llvm-5.0.0:5::gentoo  USE="libffi ncurses -debug -doc -gold -libedit {-test}" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" 22,864 KiB
[ebuild  N     ]     sys-devel/llvm-common-5.0.0::gentoo  0 KiB

Total: 7 packages (7 new), Size of downloads: 38,254 KiB
```
これは何もしないでclangのインストールをしようとした際の依存パッケージです。  
代替ライブラリも一緒にインストールするには2つの方法があります  
<dl>
 <dt>
1. clang-runtimeのUSEフラグにlibcxx compiler-rtを追加
 </dt>
 <dd>
compiler-rtはデフォルトで入ってるぽい
 </dd>
 <dt>
 2. clangのUSEフラグにdefault-libcxx default-compiler-rtを追加する
 </dt>
 <dd>
これを使うと、ライブラリの指定なしでコンパイルしたときに代替ライブラリの方をリンクしてくれる
(すいません、この部分説明が雑です。あとで書き直します）
 </dd>
</dl>

今回は1.の方でやってみました。  
ということで、package.useに追加  
```
localhost ~ # cat /etc/portage/package.use/llvm
sys-devel/clang-runtime libcxx
```
```
localhost ~ # emerge -ptDvv clang

These are the packages that would be merged, in reverse order:

Calculating dependencies... done!
[nomerge       ] sys-devel/clang-5.0.0:5::gentoo  USE="static-analyzer -debug -default-compiler-rt -default-libcxx -doc {-test} -xml (-z3)" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" PYTHON_TARGETS="python2_7" 
[ebuild  N     ]  sys-devel/clang-runtime-5.0.0:5.0.0::gentoo  USE="compiler-rt libcxx openmp sanitize" 0 KiB
[ebuild  N     ]   sys-libs/compiler-rt-5.0.0:5.0.0::gentoo  USE="clang {-test}" 0 KiB
[ebuild  N     ]    sys-devel/clang-5.0.0:5::gentoo  USE="static-analyzer -debug -default-compiler-rt -default-libcxx -doc {-test} -xml (-z3)" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" PYTHON_TARGETS="python2_7" 0 KiB
[ebuild  N     ]   sys-libs/libcxx-5.0.0::gentoo  USE="libcxxabi libunwind static-libs -libcxxrt {-test}" 1,484 KiB
[ebuild  N     ]    sys-libs/libcxxabi-5.0.0::gentoo  USE="libunwind static-libs {-test}" 510 KiB
[ebuild  N     ]   sys-libs/libomp-5.0.0::gentoo  USE="-hwloc -ompt {-test}" 0 KiB
[ebuild  N     ]   sys-libs/compiler-rt-sanitizers-5.0.0:5.0.0::gentoo  USE="{-test}" 0 KiB
[ebuild  N     ]    sys-devel/llvm-5.0.0:5::gentoo  USE="libffi ncurses -debug -doc -gold -libedit {-test}" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" 0 KiB
[nomerge       ] sys-libs/libcxxabi-5.0.0::gentoo  USE="libunwind static-libs {-test}" 
[ebuild  N     ]  sys-libs/libunwind-1.2.1:7::gentoo  USE="static-libs -debug -debug-frame -doc -libatomic -lzma" 763 KiB
[nomerge       ] sys-libs/libcxxabi-5.0.0::gentoo  USE="libunwind static-libs {-test}" 
[nomerge       ]  sys-devel/llvm-5.0.0:5::gentoo  USE="libffi ncurses -debug -doc -gold -libedit {-test}" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" 
[ebuild  N     ]   sys-devel/llvm-common-5.0.0::gentoo  0 KiB

Total: 10 packages (10 new), Size of downloads: 2,756 KiB
```
このリストにあるlibunwindですが、実は使えるライブラリは2つあります。
<dl>
<dt>libunwind</dt>
<dd>savannah.nongnu.orgのやつ</dd>
<dt>llvm-libunwind</dt>
<dd>llvmのやつ</dd>
</dl>
今回はllvm-libunwindを使います。  
いったん、libunwindをmaskしましょう。  

```
localhost ~ # nano /etc/portage/package.mask/unwind

sys-libs/libunwind
```
```
localhost ~ # emerge -ptDvv clang

These are the packages that would be merged, in reverse order:

Calculating dependencies... done!
[nomerge       ] sys-devel/clang-5.0.0:5::gentoo  USE="static-analyzer -debug -default-compiler-rt -default-libcxx -doc {-test} -xml (-z3)" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" PYTHON_TARGETS="python2_7" 
[ebuild  N     ]  sys-devel/clang-runtime-5.0.0:5.0.0::gentoo  USE="compiler-rt libcxx openmp sanitize" 0 KiB
[ebuild  N     ]   sys-libs/compiler-rt-5.0.0:5.0.0::gentoo  USE="clang {-test}" 0 KiB
[ebuild  N     ]    sys-devel/clang-5.0.0:5::gentoo  USE="static-analyzer -debug -default-compiler-rt -default-libcxx -doc {-test} -xml (-z3)" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" PYTHON_TARGETS="python2_7" 0 KiB
[ebuild  N     ]   sys-libs/libcxx-5.0.0::gentoo  USE="libcxxabi libunwind static-libs -libcxxrt {-test}" 1,484 KiB
[ebuild  N     ]    sys-libs/libcxxabi-5.0.0::gentoo  USE="libunwind static-libs {-test}" 510 KiB
[ebuild  N     ]     sys-libs/llvm-libunwind-5.0.0::gentoo  USE="static-libs -debug" 71 KiB
[ebuild  N     ]   sys-libs/libomp-5.0.0::gentoo  USE="-hwloc -ompt {-test}" 0 KiB
[ebuild  N     ]   sys-libs/compiler-rt-sanitizers-5.0.0:5.0.0::gentoo  USE="{-test}" 0 KiB
[ebuild  N     ]    sys-devel/llvm-5.0.0:5::gentoo  USE="libffi ncurses -debug -doc -gold -libedit {-test}" LLVM_TARGETS="AMDGPU BPF NVPTX (X86) -AArch64 -ARM -Hexagon -Lanai -MSP430 -Mips -PowerPC -Sparc -SystemZ -XCore" 0 KiB
[ebuild  N     ]     sys-devel/llvm-common-5.0.0::gentoo  0 KiB

Total: 10 packages (10 new), Size of downloads: 2,064 KiB
```
あとはemerge clangでインストールです。  
  
## テストコンパイル
### コンパイル
先ほどのtest.cppをコンパイルしてみましょう  
libstdc++,libgccをリンクしないでコンパイルするには  
コンパイルオプションに以下のものを追加いたします  
```
-stdlib=libc++ -rtlib=compiler-rt
```
　
追加しないでコンパイルした場合
```
localhost ~ # clang++ -o test test.cpp 
localhost ~ # ./test 
Hello World
localhost ~ # ldd test
        linux-vdso.so.1 (0x00007ffcf3d6b000)
        libstdc++.so.6 => /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/libstdc++.so.6 (0x00007f6ed32c6000)
        libm.so.6 => /lib64/libm.so.6 (0x00007f6ed2faf000)
        libgcc_s.so.1 => /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/libgcc_s.so.1 (0x00007f6ed2d98000)
        libc.so.6 => /lib64/libc.so.6 (0x00007f6ed29e9000)
        /lib64/ld-linux-x86-64.so.2 (0x00007f6ed36c7000)
localhost ~ # 
```
  
追加してコンパイルした場合
```
localhost ~ # clang++ -stdlib=libc++ -rtlib=compiler-rt -o test test.cpp 
localhost ~ # ./test 
Hello World
localhost ~ # ldd test
        linux-vdso.so.1 (0x00007ffcbb57e000)
        libc++.so.1 => /usr/lib64/libc++.so.1 (0x00007fccd6eca000)
        libc++abi.so.1 => /usr/lib64/libc++abi.so.1 (0x00007fccd6ca1000)
        libunwind.so.1 => /usr/lib64/libunwind.so.1 (0x00007fccd6a94000)
        libm.so.6 => /lib64/libm.so.6 (0x00007fccd677d000)
        libc.so.6 => /lib64/libc.so.6 (0x00007fccd63ce000)
        libpthread.so.0 => /lib64/libpthread.so.0 (0x00007fccd61ae000)
        libdl.so.2 => /lib64/libdl.so.2 (0x00007fccd5faa000)
        /lib64/ld-linux-x86-64.so.2 (0x00007fccd7181000)
```
リンク先からlibstdc++, libgccがなくなりました。  
ただ、ここにはまだ落とし穴があります。  
-v オプションをつけて、詳細を見てみましょう  

```
localhost ~ # clang++ -v -stdlib=libc++ -rtlib=compiler-rt -o test test.cpp
clang version 5.0.0 (tags/RELEASE_500/final)
Target: x86_64-pc-linux-gnu
Thread model: posix
InstalledDir: /usr/lib/llvm/5/bin
Selected GCC installation: /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0
Candidate multilib: .;@m64
Candidate multilib: 32;@m32
Selected multilib: .;@m64
 "/usr/lib64/llvm/5/bin/clang-5.0" -cc1 -triple x86_64-pc-linux-gnu -emit-obj -mrelax-all -disable-free -disable-llvm-verifier -discard-value-names -main-file-name test.cpp -mrelocation-model static -mthread-model posix -mdisable-fp-elim -fmath-errno -masm-verbose -mconstructor-aliases -munwind-tables -fuse-init-array -target-cpu x86-64 -v -dwarf-column-info -debugger-tuning=gdb -resource-dir /usr/lib64/llvm/5/bin/../../../../lib/clang/5.0.0 -internal-isystem /usr/include/c++/v1 -internal-isystem /usr/local/include -internal-isystem /usr/lib64/llvm/5/bin/../../../../lib/clang/5.0.0/include -internal-externc-isystem /include -internal-externc-isystem /usr/include -fdeprecated-macro -fdebug-compilation-dir /root -ferror-limit 19 -fmessage-length 200 -fobjc-runtime=gcc -fcxx-exceptions -fexceptions -fdiagnostics-show-option -fcolor-diagnostics -o /tmp/test-a94c1f.o -x c++ test.cpp
clang -cc1 version 5.0.0 based upon LLVM 5.0.0 default target x86_64-pc-linux-gnu
ignoring nonexistent directory "/usr/local/include"
ignoring nonexistent directory "/include"
#include "..." search starts here:
#include <...> search starts here:
 /usr/include/c++/v1
 /usr/lib64/llvm/5/bin/../../../../lib/clang/5.0.0/include
 /usr/include
End of search list.
 "/usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/../../../../x86_64-pc-linux-gnu/bin/ld" --eh-frame-hdr -m elf_x86_64 -dynamic-linker /lib64/ld-linux-x86-64.so.2 -o test /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/../../../../lib64/crt1.o /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/../../../../lib64/crti.o /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/crtbegin.o -L/usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0 -L/usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/../../../../lib64 -L/usr/lib64/llvm/5/bin/../lib64 -L/lib/../lib64 -L/usr/lib/../lib64 -L/usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/../../../../x86_64-pc-linux-gnu/lib -L/usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/../../.. -L/lib -L/usr/lib /tmp/test-a94c1f.o -lc++ -lm /usr/lib64/llvm/5/bin/../../../../lib/clang/5.0.0/lib/linux/libclang_rt.builtins-x86_64.a -lc /usr/lib64/llvm/5/bin/../../../../lib/clang/5.0.0/lib/linux/libclang_rt.builtins-x86_64.a /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/crtend.o /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/../../../../lib64/crtn.o
```
最後のリンクのところには  
```
... /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/crtbegin.o ... /usr/lib/gcc/x86_64-pc-linux-gnu/7.2.0/crtend.o
```
これらはELFバイナリの起動・終了用のバイナリで、gccに含まれます。  
インストールしたパッケージには  
（あらかじめgentoolkitをインストールしておいてください）  
```
localhost ~ # equery files -f obj compiler-rt compiler-rt-sanitizers llvm-libunwind libcxxabi libcxx llvm-common llvm libomp clang-runtime clang | egrep "crt(begin|end)\.o"
localhost ~ # 
```
入っていません。  

いろいろとググってみると[こんな話](https://reviews.llvm.org/D28791)が  
少なくとも、clang（というかllvm）で用意はされていないよう...
```
…On other systems like Darwin where crtbegin.o and crtend.o are not used at all or NetBSD or OpenBSD where crtbegin.o and crtend.o are supplied by the C library these aren't needed which is why restricted this component to Linux for now.
```
で、NetBSDやOpenBSDでは、C libraryで用意されているみたいです。  
  
### csu （C Start Up?） インストール
さて、困りました  
linuxの場合では、自前で用意しなければならなそう。  
どうしたものかと探してみると...  おぉ、さすがgentoo  
  
[パッケージが用意されてる！！](https://packages.gentoo.org/packages/sys-libs/netbsd-csu)  
  
で、csuって何？ってことで調べてみましたが、あまり明確な説明は見つからず（C StartUp じゃないかという説明はあるけど、はっきりしない）  
  
ともかく、このパッケージでcrtbegin.o、crtend.oがインストールできるので、これを使いましょう  
```
localhost ~ # emerge -ptDvv netbsd-csu

These are the packages that would be merged, in reverse order:

Calculating dependencies... done!
[ebuild  N     ] sys-libs/netbsd-csu-7.1::gentoo  0 KiB
[ebuild  N     ]  virtual/pmake-1::gentoo  0 KiB
[ebuild  N     ]   sys-devel/bmake-20170812::gentoo  0 KiB

Total: 3 packages (3 new), Size of downloads: 0 KiB
```
bmakeとは、NetBSD makeで、NetBSDのpkgsrcをビルドするのに用いられるそうです。  
(NetBSDのソースなので、これが必要みたい)  
```
localhost ~ # emerge -tDvv netbsd-csu

These are the packages that would be merged, in reverse order:

Calculating dependencies... done!
[ebuild  N     ] sys-libs/netbsd-csu-7.1::gentoo  0 KiB
[ebuild  N     ]  virtual/pmake-1::gentoo  0 KiB
[ebuild  N     ]   sys-devel/bmake-20170812::gentoo  0 KiB

Total: 3 packages (3 new), Size of downloads: 0 KiB

…

>>> Installing (3 of 3) sys-libs/netbsd-csu-7.1::gentoo
 * checking 6 files for package collisions
>>> Merging sys-libs/netbsd-csu-7.1 to /
--- /usr/
--- /usr/share/
--- /usr/share/doc/
>>> /usr/share/doc/netbsd-csu-7.1/
>>> /usr/share/doc/netbsd-csu-7.1/README.bz2
--- /usr/lib64/
>>> /usr/lib64/crtend.o
>>> /usr/lib64/crtbeginS.o
>>> /usr/lib64/crtbegin.o
>>> /usr/lib64/crtendS.o -> crtend.o
>>> /usr/lib64/crtbeginT.o -> crtbegin.o
>>> sys-libs/netbsd-csu-7.1 merged.
>>> Regenerating /etc/ld.so.cache...

>>> Recording sys-libs/netbsd-csu in "world" favorites file...
>>> Auto-cleaning packages...

>>> No outdated packages were found on your system.

 * GNU info directory index is up-to-date.
```
