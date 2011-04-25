# Hello Trema! (in Ruby)

Let us get started with the first Trema application "Hello trema". 
The message "Hello trema" is printed out, and the related source code is as follows:

```ruby
class HelloController < Controller
  def start
    info "Hello trema!"
  end
end
```

"Hello trema!" is the simplest Trema program, and it also contains the mandatory part for a Trema application. It is a program with only five lines of source code.

Let us give a brief explanation on it.

## Inheritance from class Controller

All of the Trema applications inherit from class Controller. 
Various methods are declared or defined and the implicit initialization is also implemented in class Controller.

For example, <tt>start</tt> method is defined and invoked automatically at runtime.

```ruby
  def start
    info "Hello trema!"
  end
```

## Printing out messages

<tt>info()</tt> is one of the functions of Trema for printing out messages. It is used as follows. 

```ruby
  info( "Hello trema!" );
```

In the above example, "Hello trema!" is passed as an argument. It will be printed out to stdout or the log file in a specific format. 

According to their severity levels, the functions of Trema can be divided into six categories as follows. We will explain how to set the severity level of a message and how to set the output location in Trema later.

* <tt>critical()</tt>
* <tt>error()</tt>
* <tt>warn()</tt>
* <tt>notice()</tt>
* <tt>info()</tt>
* <tt>debug()</tt>

## Execution

OK, let us try to run it。It is noted that the command of <tt>trema run</tt> can be used to run any Trema applications.

```bash
% ./trema run hello_trema.rb
Hello trema!  # It can be terminated by Ctrl-c.
```

How do you like Trema now? Hope you can enjoy developing your Trema applications in this way.


# Connecting it to a switch

We have shown the basic format of a Trema program. In the following part, we try to develop another Trema application, connect it to a OpenFlow switch, and print out the unique ID of the OpenFlow switch ( it is also called Datapath unique ID, datapath_id ). If you know the unique ID of the OpenFlow switch, you may further control it.

## Virtual OpenFlow switch

Wait a minute. Is it OK even I do not have an OpenFlow switch?

Don't worry about it. Supporting virtual network is one of the powerful features provided by Trema. Trema virtual network consists of virtual OpenFlow switches and virtual hosts. You can run your programs directly on the Trema virtual network. It means that you can develop, test and run your Trema programs without real OpenFlow switches. Moreover, your Trema programs can be used on the real hardware platform without any modification further. It sounds cool, right? OK, let us create a virtual switch first.

## Defining a virtual switch

To launch a virtual switch, you should add the following lines to the configure file <tt>trema.conf</tt>, which lies in the same directory as command <tt>trema</tt>. Then the defined virtual switch launches automatically when <tt>trema run</tt> is executed.

```ruby
vswitch {
  datapath_id "0xabc"
}
```

datapath\_id は 64 ビットの任意の 16 進数を指定できます。適当な値を選んでください。

## スイッチ接続イベントの捕捉

Trema は OpenFlow スイッチと接続が完了すると <tt>switch\_ready</tt> イベントを発生します。そこで、スイッチが接続したことを知るには <tt>switch\_ready</tt> ハンドラメソッドを定義し、<tt>switch\_ready</tt> イベントを捕捉すればよいことになります。

```ruby
class HelloController < Controller
  def switch_ready datapath_id
    info "Hello %#x from #{ ARGV[ 0 ] }!" % datapath_id
  end
end
```

ハンドラ <tt>switch\_ready</tt> の中では得られた <tt>datapath\_id</tt> を <tt>info()</tt> で表示しています。

## 実行

それではさっそく実行してみましょう。手順はさきほどとまったく同じです。
実行する前に、さきほどの設定ファイルが trema.conf として trema コマンドと同じディレクトリにあることを確認してください。

```bash
% ./trema run hello_trema.rb
Hello 0xabc from hello_trema.rb!  # Ctrl-c で停止
```

無事、仮想スイッチの datapath\_id が表示されました。後のチュートリアルではこの datapath\_id を使って実際にスイッチに対していろいろな操作をしてみましょう。


# まとめ

このチュートリアルではすべての Trema アプリケーションのテンプレートとなる "Hello trema!" アプリケーションを書きました。また、これを改造して OpenFlow 対応スイッチの datapath\_id を取得できるようにしました。学んだことは次の 6 つです。

* すべての Trema アプリは <tt>Controller</tt> クラスを継承
* <tt>info()</tt> でメッセージを出力
* <tt>trema.conf</tt> 内の <tt>vswitch</tt> で仮想スイッチを定義
* <tt>switch\_ready()</tt> メソッドで <tt>switch\_ready</tt> イベントに対するハンドラを定義
