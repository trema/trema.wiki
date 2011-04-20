# Hello trema!

Let us get started with the first Trema application "Hello trema". 
Its source code is as follows:

```c
#include "trema.h"

int main( int argc, char *argv[] ) {
  init_trema( &argc, &argv );
  info( "Hello trema!" );
  start_trema();
  return 0;
}
```

"Hello trema!" is the simplest Trema program, and it also contains the mininum requirement (only in 8 lines) for a Trema application. 

We give a brief explaination on it.


## Including Trema header file

First, all of the Trema applications begin with <tt>\#include</tt>.

```c
#include "trema.h"
```

It includes all necessary header files for all Trema applications.

## Initialization

<tt>init_trema()</tt> is invoked to initialize Trema framework. 

```c
  init_trema( &argc, &argv );
```

Please pay attention to the arguments <tt>argc</tt> and <tt>argv</tt> passed to <tt>main()</tt>. their data type is pointer. They are used to parse the option from runtime command line. Since in "Hello Trema" command line option is not used, we will explain how Trema parses the command line options later.

## Output messages

<tt>info()</tt> is one of the functions of Trema for printing out message. For example, it can be invoked as follows. 

```c
  info( "Hello trema!" );
```

In this example, "Hello trema!" is passed as one argument. It will be print out to stdio or log files in a specific format. 

According to its priority level, the output functions of Trema can be divided into six categories as follows. We will explain how to set message level and its output later.

* <tt>critical()</tt>
* <tt>error()</tt>
* <tt>warn()</tt>
* <tt>notice()</tt>
* <tt>info()</tt>
* <tt>debug()</tt>

## Main loop

<tt>start_trema()</tt> is the start point of Trema main loop.

```c
  start_trema();
```

Trema programs are event-driven the same as Gtk or other general GUI libraries. In a word, in the main loop 
some specific events or OpenFlow messages are waited, and corresponding handler functions are invoked when they arrive.

## Building and execution

You can type following command to build it, and the executable program <tt>hello_trema</tt> is generated.

```c
% gcc -o hello_trema hello_trema.c `./trema-config --cflags --libs`
```

If you have built it succefully, try to run it by <tt>trema run</tt>, which can be used to run any Trema applications.

```bash
% ./trema run hello_trema
Hello trema!  # It can be terminated by Ctrl-c.
```

いかがでしょうか？ Trema のアプリケーションはとても簡単に書けることがわかったと思います。


# スイッチを接続してみる

ここまでで Trema アプリケーションのひながたができました。今度はこれを元にして、OpenFlow スイッチを実際に接続し、スイッチのユニーク ID (Datapath unique ID, datapath\_id とも呼ばれる) を出力するアプリケーションを書いてみましょう。スイッチのユニーク ID がわかれば、スイッチを実際に制御できるようになります。

## 仮想 OpenFlow スイッチ

ちょっと待ってください。私は OpenFlow 対応スイッチを持っていませんが大丈夫でしょうか？

心配いりません。Trema の最も強力な機能の一つとして仮想ネットワーク機能があります。これは仮想スイッチや仮想ホスト同士を接続した仮想的なネットワークトポロジ上でアプリケーションを実行する機能です。これによって、プログラマは実際に OpenFlow スイッチなどのハードウェアを準備しなくとも Trema の世界だけで開発やテストを完結できます。さらにすばらしいことに、こうして作ったアプリケーションは実際のハードウェア上でもそのまま動作します! それではこの機能を使って仮想スイッチを 1 つ作ってみましょう。

## 仮想スイッチを定義する

仮想スイッチを起動するには、次の内容の設定ファイルを <tt>trema</tt> コマンドと同じディレクトリに <tt>trema.conf</tt> として保存します。定義した仮想スイッチは <tt>trema run</tt> 実行時に自動的に起動します。

```ruby
vswitch {
  datapath_id "0xabc"
}
```

datapath\_id は 64 ビットの任意の 16 進数を指定できます。適当な値を選んでください。


## スイッチ接続イベントの捕捉

Trema は OpenFlow スイッチと接続が完了すると <tt>switch\_ready</tt> イベントを発生します。そこで、スイッチが接続したことを知るにはハンドラをセットし、<tt>switch\_ready</tt> イベントを捕捉すればよいことになります。このハンドラをセットするための API が <tt>set\_switch\_ready\_handler()</tt> です。次のように <tt>init\_trema()</tt> と <tt>start\_trema()</tt> の間で呼び出してください。

```c
#include "trema.h"

// ハンドラの定義
static void handle_switch_ready( uint64_t datapath_id, void *user_data ) {
  info( "Hello %#llx from %s!", datapath_id, user_data );
}

int main( int argc, char *argv[] ) {
  init_trema( &argc, &argv );
  set_switch_ready_handler( handle_switch_ready, argv[ 0 ] ); // ハンドラをセット
  start_trema();
  return 0;
}
```

ここで <tt>set\_switch\_ready\_handler()</tt> の第一引数 <tt>handle\_switch\_ready</tt> はハンドラの関数ポインタです。第二引数はハンドラへ渡す任意のユーザデータで、ここでは実行ファイル名 ("hello\_trema") を渡しています。

ハンドラ <tt>handle\_switch\_ready</tt> の中では得られた <tt>datapath\_id</tt> を <tt>info()</tt> で表示しています。

## コンパイルと実行

それではさっそくコンパイルして実行してみましょう。コンパイルと実行の手順はさきほどとまったく同じです。

```bash
% gcc -o hello_trema hello_trema.c `./trema-config --cflags --libs`
```

実行する前に、さきほどの設定ファイルが trema.conf として trema コマンドと同じディレクトリにあることを確認してください。

```bash
% ./trema run hello_trema
Hello 0xabc from hello_trema!  # Ctrl-c で停止
```

無事、仮想スイッチの datapath\_id が表示されました。後のチュートリアルではこの datapath\_id を使って実際にスイッチに対していろいろな操作をしてみましょう。


# まとめ

このチュートリアルではすべての Trema アプリケーションのテンプレートとなる "Hello trema!" アプリケーションを書きました。また、これを改造して OpenFlow 対応スイッチの datapath\_id を取得できるようにしました。学んだことは次の 6 つです。

* <tt>trema.h</tt> を <tt>\#include</tt> することによって必要なヘッダファイルを読み込む
* <tt>init\_trema( &argc, &argv )</tt> で Trema を初期化
* <tt>info()</tt> でメッセージを出力
* <tt>start\_trema()</tt> でアプリケーションを開始
* <tt>trema.conf</tt> 内の <tt>vswitch</tt> で仮想スイッチを定義
* <tt>set\_switch\_ready\_handler()</tt> で <tt>switch\_ready</tt> イベントに対するハンドラを定義
