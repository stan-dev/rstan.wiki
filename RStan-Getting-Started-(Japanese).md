<wiki:toc max_depth="3" />
# RStanをはじめよう
この文書は[RStan Getting Started](https://github.com/stan-dev/rstan/wiki/RStan-Getting-Started)を日本語に翻訳したものです。
## Latest Version: _2.12.1_ <small>(12 September)</small>

下の説明のほとんどはRStanの上記のバージョンに関するものです。

## 導入

RStanはStanを[R](http://www.r-project.org/) から利用するためのインターフェースです。この文書では以下の説明をします:

  * [RStanをインストールする前準備](#rstanをインストールする前準備)
  * [RStanのインストールの仕方](#rstanのインストールの仕方)
  * [RStanの使い方](#rstanの使い方)

Stanやその文法のさらなる情報が欲しい場合は以下の公式Webサイトを見てください:

  * [mc-stan.org](http://mc-stan.org/)

## RStanをインストールする前準備

### R

Rのバージョンは3.0.2かそれ以降が必要です（Macの場合、もしXcodeをアップグレードしているとRのほか、様々なライブラリの再インストールが必要になるかもしれません）。しかし、RStanは3.2.0より前のバージョンだと何らかの点でうまく動かないことが知られています（ggplot2でのプロットが失敗するでしょう。また、`rstan.package.skeleton`関数が必要なファイルをダウンロードしないなど）。バージョン3.0.2というのは、最新のRが用意できないようなリモートサーバーで作業するために必要なバージョンです。RStanはRの最新の安定板とdevelop版でテストしています。もし、あなたが管理者権限を持っているなら、特にRStanのワークショップに参加する場合、Rの最新版を使わない理由はありません。最新版のRは以下から入手できます。

https://www.r-project.org/

左のメニューの「Download」のところにある「CRAN」をクリックして、それからミラーサイトを選びます（http://cran.rstudio.com/ をオススメします。それは最も近くて信頼できるミラーサイトへリダイレクトしてくれるからです）。それからあなたのOS(Windows・Linux・Mac)にあわせてリンクをクリックします。Windowsだとダウンロードの前に「base」パッケージを選ぶもうひと手間があります。

LinuxとMacの場合はRのコマンドラインとGUIをインストールしましょう。デフォルトの設定のままで大丈夫です。

### RStudio
必須ではありませんが、ほとんどのユーザには[RStudio](https://www.rstudio.com/products/rstudio/#Desktop)をインストールすることを強くオススメします。.stanファイル（Stanのモデルを書くファイル）に完璧ではありませんが対応しており、（もしRStudioのバージョンが0.99.1259以降なら）Stan 2.10以降の文法にあわせてシンタックスハイライトもされます。

- [Download RStudio](https://www.rstudio.com/products/rstudio/download/)

### C++コンパイラ
この節ではWindowsの場合に、C++コンパイラをインストールする方法を以下で説明します。

* Macの場合、[RStan Mac OS X Prerequisite Installation Instructions ](https://github.com/stan-dev/rstan/wiki/RStan-Mac-OS-X-Prerequisite-Installation-Instructions) を見てください。
* Linuxの場合、使っているディストリビューションのパッケージマネージャーを使ってビルドに必要なものと最近のg++かclang++をインストールしてください。

RtoolsはRとうまく連携できるC++コンパイラを提供します。Rtoolsは主にGNU makeとGNU gccとUNIXライクなプラットフォームで一般的に使われるコマンド群を含みます。

#### Rtoolsのダウンロード
Rtoolsを http://cran.r-project.org/bin/windows/Rtools/ からインストールできます。もし、インストールしたRのバージョンが`3.3.x`ならば、Rtools33.exeをダウンロードして実行してください。もし、バージョンが3.2.xかそれより下ならば、Rtools33.exeを使わないで、インストールしたRのバージョンにあったなかで最も新しい「frozen」になっているRtoolsを選んでください。もし、複数のバージョンのRを使いたいならば、複数のバージョンのRtoolsを入れて使うことも可能です。しかし、Stanのプログラムをコンパイルするために何らかの環境変数をいじる必要があるでしょう。

#### Rtoolsのインストール
Rtoolsをインストールする際に、環境変数`PATH`を編集するステップに注意してください。以下の画像で示したように、このオプションにチェックを入れましょう（何もタイプする必要はありません。ただチェックするだけです）。こうすることで、RからC++コンパイラを使えるようになります。

![editpathrtools](https://raw.github.com/wiki/stan-dev/rstan/editpathrtools.png)

#### RからRtoolsが使えるか確認する
* 新しくRを起動します。
* `Sys.getenv("PATH")`を実行して、環境変数`PATH`にRtoolsが含まれているかチェックします。もし、Rtoolsを`c:\\Rtools`にインストールした場合、以下のような出力が見えるはずです。

```text
> Sys.getenv('PATH')
[1] "c:\\\\Rtools\\\\bin;c:\\\\Rtools\\\\gcc-4.6.3\\\\bin;...
```
上の出力の例では、はじめの方が`c:\\Rtools\\bin` and `c:\\Rtools\\gcc-4.x-y\\bin`となっています。もし、Rtoolsを`c:\\Rtools`にインストールして、これら2つが出てこなかったら、上の**Rtoolsのインストール**の節に書いてあることにきちんと従ったか確かめてください。もし、うまくいかなかったら、選択肢は二つあります。一つ目はRtoolsを再インストールすることで、もう一つは環境変数`PATH`を手動で編集することです。簡単なので、前者の方をまずはオススメします。

* Rから本当に`g++`を呼び出せるかチェックします。例えば、以下のようにしてRからgccのバージョンを見ることができます。

```
> system('g++ -v')
Using built-in specs.
COLLECT_GCC=c:\Rtools\GCC-46~1.3\bin\G__~1.EXE
COLLECT_LTO_WRAPPER=c:/rtools/gcc-46~1.3/bin/../libexec/gcc/i686-w64-mingw32/4.6.3/lto-wrapper.exe
Target: i686-w64-mingw32
Configured with: /data/gannet/ripley/Sources/mingw-test3/src/gcc/configure --host=i686-w64-mingw32 --build=x86_64-linux-gnu --target=i686-w64-mingw32 --with-sysroot=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/mingw32 --prefix=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/mingw32 --with-gmp=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/prereq_install --with-mpfr=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/prereq_install --with-mpc=/data/gannet/ripley/Sources/mingw-test3/mingw32mingw32/prereq_install --disable-shared --enable-static --enable-targets=all --enable-languages=c,c++,fortran --enable-libgomp --enable-sjlj-exceptions --enable-fully-dynamic-string --disable-nls --disable-werror --enable-checking=release --disable-win32-registry --disable-rpath --disable-werror CFLAGS='-O2 -mtune=core2 -fomit-frame-pointer' LDFLAGS=
Thread model: win32
gcc version 4.6.3 20111208 (prerelease) (GCC)

> system('where make')
c:\Rtools\bin\make.exe
```

### コンパイルの設定

この小節に書いてあることは必須ではありません、やらなくてもRStanは動くからです。でも設定することを強くオススメします。もし個人のMakevarsファイルをまだ持っていないなら[このリンク先](https://cran.r-project.org/doc/manuals/r-release/R-admin.html#Customizing-package-compilation)に従って作りましょう。
以下の手順はRを起動して、そのMakevarsファイルをRで作る例です（R GUIでもターミナル上で起動したRでもオススメしたRStudioを起動して実行してもOKです）。

```R
dotR <- file.path(Sys.getenv("HOME"), ".R")
if (!file.exists(dotR)) dir.create(dotR)
M <- file.path(dotR, "Makevars")
if (!file.exists(M)) file.create(M)
cat("\nCXXFLAGS=-O3 -mtune=native -march=native -Wno-unused-variable -Wno-unused-function",
    file = M, sep = "\n", append = TRUE)
```
ひとつ注意があります。Rのパッケージの中にはコンパイルの設定が平凡な場合だけをテストしているものがあって、上で設定したようにコンパイルの最適化レベルを3にすると、そういうパッケージをソースからインストールする時に不具合がでるかもしれません。

さらに、__OS Xの場合だけ__ （clang++はインストールしたとして）以下をR上で実行する必要があります。
```R
cat("\nCC=clang", "CXX=clang++ -arch x86_64 -ftemplate-depth-256",
    file = M, sep = "\n", append = TRUE)
```

Rのバージョン3.3.xを使うと、C++11をサポートしているg++ 4.9.xに対応したWindows用Rtoolsをダウンロードして使うことができます。今のところStanではg++ 4.6とそれより前のバージョンではC++11をサポートしていません。しかし、g++の4.6よりあとのバージョンとclang++の最近のバージョンを使うとStanでもC++11は使えるとは思います。

C++11を使うかどうかに関わらず、もしRtools33（かそれ以降）を使うなら、以下を一度実行する必要があります。
（訳注：もしRtoolsを`C:\Rtools`にインストールした場合は不要です。Cドライブ直下でないところにインストールした場合、以下のように`.Rprofile`で`BINPREF`を定義する、もしくはWindowsの環境変数を直接編集して設定する、もしくは`(Rのインストールフォルダ)\etc\x64\Makeconf`の19行目あたりの`BINPREF`を編集する必要があります）
```R
cat('Sys.setenv(BINPREF = "C:/Rtools/mingw_$(WIN)/bin/")',
    file = file.path(Sys.getenv("HOME"), ".Rprofile"), 
    sep = "\n", append = TRUE)
```

もしg++のversion 6かそれ以上を使う場合、 Stanに関係がない警告が出力されるのを止めたいと思うかもしれません。それには次を実行します。
```R
cat("\nCXXFLAGS += -Wno-ignored-attributes -Wno-deprecated-declarations", 
    file = M, sep = "\n", append = TRUE)
```

以下を実行することで、設定が正しいか確かめることができます。
```R
cat(readLines(M), sep = "\n")
```
もし正しくなければ、ファイルのパスを以下で確かめて、そのファイルをテキストエディタで開いて編集することもできます。
```R
cat(M)
```

## RStanのインストールの仕方
やっとRStanをインストールする準備ができました！以下のステップに順に従うとRStanをインストールできます。

- Rを起動します（R GUIでもターミナル上で起動したRでもオススメしたRStudioを起動して実行してもOKです）。
- rstanパッケージの最新版とそれが依存しているパッケージを以下のように明示的に指定してCRANからインストールします。

```R
# もしhttpsを使ったダウンロードに対応していないならば、httpsの「s」を取って実行してください
install.packages('rstan', repos='https://cloud.r-project.org/', dependencies=TRUE)
```

`dependencies=TRUE`を省略しないでください。

- Stanがちょうどバージョンアップをしている最中（StanのリリースはされたけどCRANのrstanのバイナリの最新版ができあがっていない状態）の場合には、上記の`install.packages`関数を実行する代わりに[ここ](https://github.com/stan-dev/rstan/wiki/RStan-Transition-Periods)を読んでインストールする必要があります。
- それでもうまくいかない場合、ソースからインストールすることを試してもよいかもしれません。

```R
# 注：以下の「4」をビルドに使いたいコア数に置き換えてください
Sys.setenv(MAKEFLAGS = "-j4")
install.packages("rstan", type = "source")
```

* **Rの再起動** インストールの後はたぶんRの再起動が必要です。 そしてrstanパッケージを呼び出す前に以前のバージョンのRStanによって作られた何らかのオブジェクトが勝手にloadされないか確かめてください。

* Rで以下を実行して、C++が動くか確かめてください。
```R
fx <- inline::cxxfunction( signature(x = "integer", y = "numeric" ) , '
  return ScalarReal( INTEGER(x)[0] * REAL(y)[0] ) ;
')
fx( 2L, 5 ) # 10になるはずです
```

## RStanの使い方

### rstanのload
パッケージ名は「rstan」（すべて小文字）です、だから `library(rstan)` でrstanをloadする必要があります。
```R
library(rstan) # スタートアップのメッセージが表示される
```
スタートアップのメッセージにあるように、もしマルチコアでメモリも十分にあるローカルマシンでrstanを使って並列で推定計算を実行させたい場合には、以下を実行します。
```R
rstan_options(auto_write = TRUE)
options(mc.cores = parallel::detectCores())
```
これらのoptionはそれぞれ、再コンパイルをしなくてすむようにコンパイル後のStanプログラムをハードディスクに保存すること、複数のマルコフ連鎖を並列で実行することを指定しています。

### 例 1: Eight Schools

これはGelman _et al_ (2003)の5.5節にある例です。8つの学校における教育の効果を研究したものです。簡単のため、この例を「eight schools」と呼びます。

はじめに、このモデルを`8schools.stan`という名前で保存します。中身は以下の通りです（ファイルは[ここ](https://raw.github.com/wiki/stan-dev/rstan/8schools.stan)で見ることができます）。

```text
data {
  int<lower=0> J;         // 学校の数
  real y[J];              // 推定されている教育の効果
  real<lower=0> sigma[J]; // 教育の効果の標準誤差
}

parameters {
  real mu;
  real<lower=0> tau;
  real eta[J];
}

transformed parameters {
  real theta[J];
  for (j in 1:J)
    theta[j] = mu + tau * eta[j];
}

model {
  target += normal_lpdf(eta | 0, 1);
  target += normal_lpdf(y | theta, sigma);
}
```

このモデルでは、`theta`をparametersとして直接的に宣言する代わりに、`mu`と`eta`を使って`theta`を作りtransformed parametersにしています。このようにパラメータ化することでより効率的にサンプリングできます。[`8schools.stan`](https://raw.github.com/wiki/stan-dev/rstan/8schools.stan)を作業ディレクトリに置いたとすると、以下のRコードでデータを用意をしてモデルをフィッティングさせることができます。

```R
schools_dat <- list(J = 8,
                    y = c(28,  8, -3,  7, -1,  1, 18, 12),
                    sigma = c(15, 10, 16, 11,  9, 11, 10, 18))

fit <- stan(file = '8schools.stan', data = schools_dat,
            iter = 1000, chains = 4)
```

`stan`関数の`model_code`引数を使うことでStanのモデルをRコード内の文字列で指定することもできます。しかしながら、これはオススメできません。

`stan`関数から返された`fit`オブジェクトは`stanfit`クラスのS4オブジェクトです。 `print`・`plot`・`pairs`のような関数はフィットした結果と関連しており、このあとのコードを使って`fit`の中の結果を取り出すことができます。`print`はモデルのパラメータに加えて`lp__`という名前の対数事後確率（log-posterior）の要約を表示します（このあとの出力例を見てください）。他の関数や`stanfit`クラスの詳細が知りたい場合は、`stanfit`クラスのヘルプを見てください。

特に、MCMCサンプルを得るには`stanfit`オブジェクトに対して`extract`関数を使います。 `extract`は`stanfit`オブジェクトから、興味あるパラメータのarraysのlistもしくは1つのarrayとしてMCMCサンプルを取り出します。さらに、`as.array`と`as.matrix`というS3関数が定義されています（R上で`help("as.array.stanfit")`を使ってヘルプを見てください）。

```R
print(fit)
plot(fit)
pairs(fit, pars = c("mu", "tau", "lp__"))

la <- extract(fit, permuted = TRUE) # arraysのlistを返す
mu <- la$mu

### iterations, chains, parametersの3次元arrayを返す
a <- extract(fit, permuted = FALSE)

### stanfitオブジェクトにS3関数のas.array（やas.matrix）を使う
a2 <- as.array(fit)
m <- as.matrix(fit)
```

```text
> print(fit, digits = 1)
Inference for Stan model: schools_code.
4 chains, each with iter=1000; warmup=500; thin=1;
post-warmup draws per chain=500, total post-warmup draws=2000.

         mean se_mean  sd  2.5%  25%  50%  75% 97.5% n_eff Rhat
mu        7.9     0.2 4.9  -2.1  4.5  7.9 11.0  17.8   422    1
tau       6.3     0.3 5.0   0.2  2.5  5.2  8.9  18.7   214    1
eta[1]    0.4     0.0 0.9  -1.5 -0.2  0.4  1.0   2.1   928    1
eta[2]    0.0     0.0 0.9  -1.8 -0.6  0.0  0.5   1.8  1640    1
eta[3]   -0.2     0.0 1.0  -2.1 -0.8 -0.2  0.4   1.8  1243    1
eta[4]    0.0     0.0 0.9  -1.7 -0.6  0.0  0.6   1.7  1421    1
eta[5]   -0.3     0.0 0.9  -2.0 -1.0 -0.4  0.3   1.5   883    1
eta[6]   -0.2     0.0 0.9  -2.0 -0.8 -0.2  0.4   1.6   926    1
eta[7]    0.4     0.0 0.9  -1.4 -0.2  0.4  0.9   2.1   969    1
eta[8]    0.1     0.0 1.0  -1.8 -0.6  0.1  0.7   2.0  1365    1
theta[1] 11.4     0.3 8.1  -1.4  5.9 10.3 15.2  30.6   574    1
theta[2]  7.7     0.2 6.1  -3.7  3.9  7.8 11.4  19.5   762    1
theta[3]  5.8     0.3 7.9 -12.1  1.8  6.5 10.5  19.9   715    1
theta[4]  8.0     0.2 6.5  -5.4  3.9  8.1 12.3  20.2   977    1
theta[5]  5.0     0.3 6.7 -10.3  1.3  5.7  9.5  16.5   667    1
theta[6]  6.0     0.2 6.6  -8.4  2.0  6.2 10.2  18.6   976    1
theta[7] 10.8     0.3 6.8  -1.1  6.2 10.2 14.9  26.0   596    1
theta[8]  8.6     0.3 7.9  -6.1  4.0  8.1 12.6  27.7   629    1
lp__     -5.0     0.1 2.6 -10.7 -6.6 -4.8 -3.1  -0.5   367    1

Samples were drawn using NUTS2 at Fri Apr 12 22:09:54 2013.
For each parameter, n_eff is a crude measure of effective sample size,
and Rhat is the potential scale reduction factor on split chains (at
convergence, Rhat=1).
```

さらに、BUGS（やJAGS）と同様に、CmdStan（Stanのコマンドラインインターフェース）を使うにはすべてのデータをRのdumpファイルの形式で持っておく必要があります。dumpファイルがある場合、rstanには`read_rdump`という関数があり、これを使って全てのデータを1つのRの名前付きリストとして読み込むことができます。例えば、作業ディレクトリに以下の中身を持つ "8schools.rdump" という名前のファイルがあるとします。

```R
J <- 8
y <- c(28,  8, -3,  7, -1,  1, 18, 12)
sigma_y <- c(15, 10, 16, 11,  9, 11, 10, 18)
```
そうすると以下のように "8schools.rdump" からデータを読み込むことができます。
```R
schools_dat <- read_rdump('8schools.rdump')
```
dumpファイルはRの`source`関数を使って読み込むこともでき、dumpファイル内の各変数はグローバル環境内のオブジェクトとなります。この場合、Stanを実行する時の`stan`関数の`data`引数を省略することができます。`stan`関数は 8schools.stan のdataブロックにある変数名と同じ名前のオブジェクトを呼び出された環境から探すからです。すなわち、
```R
source('8schools.rdump')
fit <- stan(file = '8schools.stan', iter = 1000, chains = 4)
```

### 例 2: Rats

Ratsの例も人気のある例です。 例えば、[ここ](http://www.openbugs.net/Examples/Rats.html)に[OpenBUGS](http://www.openbugs.net)バージョンがあり、オリジナルはGelfand _et al_ (1990)です。30匹のラットの体重を1週間ごと5週間にわたって記録したデータです。データは以下の表のようになっており、体重を記録した日付を表すのに`x`を使っています。この例を試すのにリンク先のデータとモデルのコードを使うことができます（[rats.txt](https://raw.github.com/wiki/stan-dev/rstan/rats.txt)と[rats.stan](https://raw.githubusercontent.com/stan-dev/example-models/master/bugs_examples/vol1/rats/rats.stan)）。

Rat  | x=8 | x=15|x=22 | x=29|x=36 |     | Rat | x=8 | x=15|x=22 |x=29 |x=36
-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----
  1  | 151 | 199 | 246 | 283 | 320 |     | 16  | 160 | 207 | 248 | 288 | 324
  2  | 145 | 199 | 249 | 293 | 354 |     | 17  | 142 | 187 | 234 | 280 | 316
  3  | 147 | 214 | 263 | 312 | 328 |     | 18  | 156 | 203 | 243 | 283 | 317
  4  | 155 | 200 | 237 | 272 | 297 |     | 19  | 157 | 212 | 259 | 307 | 336
  5  | 135 | 188 | 230 | 280 | 323 |     | 20  | 152 | 203 | 246 | 286 | 321
  6  | 159 | 210 | 252 | 298 | 331 |     | 21  | 154 | 205 | 253 | 298 | 334
  7  | 141 | 189 | 231 | 275 | 305 |     | 22  | 139 | 190 | 225 | 267 | 302
  8  | 159 | 201 | 248 | 297 | 338 |     | 23  | 146 | 191 | 229 | 272 | 302
  9  | 177 | 236 | 285 | 350 | 376 |     | 24  | 157 | 211 | 250 | 285 | 323
 10  | 134 | 182 | 220 | 260 | 296 |     | 25  | 132 | 185 | 237 | 286 | 331
 11  | 160 | 208 | 261 | 313 | 352 |     | 26  | 160 | 207 | 257 | 303 | 345
 12  | 143 | 188 | 220 | 273 | 314 |     | 27  | 169 | 216 | 261 | 295 | 333
 13  | 154 | 200 | 244 | 289 | 325 |     | 28  | 157 | 205 | 248 | 289 | 316
 14  | 171 | 221 | 270 | 326 | 358 |     | 29  | 137 | 180 | 219 | 258 | 291
 15  | 163 | 216 | 242 | 281 | 312 |     | 30  | 153 | 200 | 244 | 286 | 324


```R
y <- read.table('https://raw.github.com/wiki/stan-dev/rstan/rats.txt', header = TRUE)
x <- c(8, 15, 22, 29, 36)
xbar <- mean(x)
N <- nrow(y)
T <- ncol(y)
rats_fit <- stan(file = 'https://raw.githubusercontent.com/stan-dev/example-models/master/bugs_examples/vol1/rats/rats.stan')
```

### 例 3: 何でも！

開発チームがBUGS example（WinBUGSに付属している例）の大部分やその他のモデルをStanで作成しており、以下を実行することで試すことができます。
```R
model <- stan_demo()
```
このあとはモデルの例をポップアップで出てきたリストから選んでいきます。はじめて`stan_demo()`を呼ぶときは、これらの例をダウンロードするかどうかを聞いてきます。option 1を選んでrstanがインストールされたディレクトリに保存するようにしましょう。そうすると、またいつか実行する時に再ダウンロードしなくてもすみます。含まれる`model`オブジェクトは`stanfit`クラスのインスタンスなので、それらに対して、　`print`・`plot`・`pairs`・`extract`を呼び出すことができます。

## さらなるヘルプ

RStanに関するさらなる詳細はrstanパッケージのvignetteに含まれるドキュメントで見ることができます。例えば、`help(stan)`や`help("stanfit-class")`を使うことで`stan`関数やS4クラスである`stanfit`のヘルプを見ることができます。
StanのサンプラーやオプティマイザーやStanの文法に関する詳細を知りたい時には<a href="http://mc-stan.org/documentation/">Stan's modeling language manual</a>を見てください。

さらに、Stanの使い方を議論したい場合には[Stan User's Mailing list](https://groups.google.com/forum/?fromgroups#!forum/stan-users)に例を投稿したり、(R)Stanについて質問してもよいでしょう。助けが必要な時は、以下に関する十分な情報もあわせて記述することが重要です。

  * Stanのモデルコード
  * データ
  * 実行するのに必要なRコード
  * `stan`関数を呼ぶときに`verbose=TRUE`かつ`cores=1`を指定して出力されたエラーメッセージのdump
  * C++コンパイラのバージョン。もし`gcc`を使っているならば`g++ -v`で得ることができます。
  * R上で`sessionInfo`関数で得ることができるRに関する情報

## References

  * Gelman, A., Carlin, J. B., Stern, H. S., and Rubin, D. B. (2003). _Bayesian Data Analysis_, CRC Press, London, 2nd Edition.
  * The Stan Development Team (2015).  [Stan Modeling Language User's Guide and Reference Manual](https://github.com/stan-dev/stan/releases/download/v2.8.0/stan-reference-2.8.0.pdf).
  * Gelfand, A. E., Hills S. E., Racine-Poon, A., and Smith A. F. M. (1990). "Illustration of Bayesian Inference in Normal Data Models Using Gibbs Sampling", Journal of the American Statistical Association, 85, 972-985.
  * [Stan](http://mc-stan.org)
  * [R](http://www.r-project.org)
  * [BUGS](http://www.mrc-bsu.cam.ac.uk/bugs/)
  * [OpenBUGS](http://www.openbugs.net/w/FrontPage)
  * [JAGS](http://mcmc-jags.sourceforge.net/)
  * [Rcpp](http://cran.r-project.org/web/packages/Rcpp/index.html)