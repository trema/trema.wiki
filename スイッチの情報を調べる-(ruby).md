# スイッチの情報を調べる

このチュートリアルではスイッチの詳しい情報を調べる Trema アプリケーションを書きます。スイッチから取得できる情報は次のとおりで、OpenFlow のスペックで詳しく定義されています。

* datapath ID
* バッファリングしておけるパケットの数
* フローテーブルの数
* ケイパビリティ
* サポートしているオープンフローのアクション
* 物理ポートの一覧


## スイッチの情報を取得する

スイッチの情報を取るためには、スイッチに features request というメッセージを投げます。

```ruby
# features request メッセージを作って送る
send_message FeaturesRequest.new, datapath_id
```

このメッセージはいつスイッチに送ればいいのでしょうか？ 答えはスイッチが準備 OK になったときです。前回のチュートリアルで作った switch_ready ハンドラの中で呼べばよいですね。

```ruby
def switch_ready datapath_id
  send_message FeaturesRequest.new, datapath_id
end
```


features request の返事を受けとるには、features_reply ハンドラを書きます。たとえば各種情報を表示するハンドラは <tt>info</tt> 関数を使って次のように書けます。

```ruby
def features_reply message
  info "datapath_id: %#x" % message.datapath_id
  info "transaction_id: %#x" % message.transaction_id
  info "n_buffers: %u" % message.n_buffers
  info "n_tables: %u" % message.n_tables
  info "capabilities: %u" % message.capabilities
  info "actions: %u" % message.actions
  info "ports: %s" % message.ports.collect { | each | each.number }.sort.join( ", " )
end
```


最終的なコードはこうなります。

```ruby
class SwitchInfoController < Controller
  def switch_ready datapath_id
    send_message FeaturesRequest.new, datapath_id
  end


  def features_reply message
    info "datapath_id: %#x" % message.datapath_id
    info "transaction_id: %#x" % message.transaction_id
    info "n_buffers: %u" % message.n_buffers
    info "n_tables: %u" % message.n_tables
    info "capabilities: %u" % message.capabilities
    info "actions: %u" % message.actions
    info "ports: %s" % message.ports.collect { | each | each.number }.sort.join( ", " )
  end
end
```


## 実行

さっそく実行してみましょう。

```irb
% ./trema
trema> vswitch { datapath_id "0xabc" }
trema> app { path "./switch_info.rb" }
trema> run
datapath_id: 0xabc
transaction_id: 0x27aa0001
n_buffers: 256
n_tables: 2
capabilities: 135
actions: 2047
ports: 65534
```

うまく仮想スイッチの情報を表示できました。ここでは、<tt>datapath_id</tt> が <tt>0xabc</tt> になっていることと、ポートの数はスイッチのコントロールポート 1 つ (65534 番) だけであることに注目してください。


## ポートの数を増やす

もうちょっと遊んでみましょう。スイッチのポートを増やし、表示されるスイッチ情報に反映されることを確認します。スイッチにポートを増やすには、次のようにあたらしくスイッチ <tt>0xdef</tt> を追加し、スイッチ間にリンクを張ります。リンクを張るには、次の link ディレクティブを使います。

```irb
trema> link スイッチ名1, スイッチ名2
```

さきほどのセッションに続けて、次のように入力します。

```irb
trema> vswitch { datapath_id "0xdef" }
trema> link "0xabc", "0xdef"  # スイッチ 0xabc と 0xdef にポートがひとつ追加される
```

実行すると、スイッチが 2 つになりポートの数もそれぞれ 2 つずつ (スイッチ間接続のポート + コントロールポート) になります。

```irb
trema> run
datapath_id: 0xdef
transaction_id: 0x7200002
n_buffers: 256
n_tables: 2
capabilities: 135
actions: 2047
ports: 1, 65534  # ポートが 2 つになった
datapath_id: 0xabc
transaction_id: 0x7200001
n_buffers: 256
n_tables: 2
capabilities: 135
actions: 2047
ports: 1, 65534  # ポートが 2 つになった
```




# まとめ

このチュートリアルではスイッチの情報を取得する Trema アプリケーションを書きました。学んだことは次の 5 つです。

* スイッチに features request メッセージを送るとスイッチの情報を取得できる
* <tt>FeaturesRequest.new</tt> で features reqeust メッセージを作る
* <tt>send\_message()</tt> で作ったメッセージを送る
* <tt>features\_reply()</tt> で features reply メッセージをハンドル
* <tt>link</tt> でスイッチ間にリンクを作る
