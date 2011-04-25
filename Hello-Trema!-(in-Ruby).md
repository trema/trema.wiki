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

## Controller クラスの継承

すべての Trema アプリケーションは Controller クラスを継承します。Controller クラスにはいろいろなメソッドが予約/定義されており、必要な初期化などを裏でやってくれます。

たとえば <tt>start</tt> メソッドを定義しておくと、起動時に自動的に呼ばれます。

```ruby
  def start
    info "Hello trema!"
  end
```

## メッセージの出力

<tt>info()</tt> は Trema 標準のメッセージ出力関数の一つです。たとえば次のようにして使います。

```ruby
  info( "Hello trema!" );
```

この例は引数として指定されたメッセージ "Hello trema!" を画面やログファイルに適切なフォーマットで出力します。

メッセージ出力関数は、重要度の順に次の 6 種類があります。メッセージレベルの設定やメッセージの出力先の設定については後のチュートリアルで説明します。

* <tt>critical()</tt>
* <tt>error()</tt>
* <tt>warn()</tt>
* <tt>notice()</tt>
* <tt>info()</tt>
* <tt>debug()</tt>

## 実行

さっそく実行してみましょう。すべての Trema アプリケーションは <tt>trema run</tt> コマンドで実行することができます。

```bash
% ./trema run hello_trema.rb
Hello trema!  # Ctrl-c で停止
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
