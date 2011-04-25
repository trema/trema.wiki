# Query switch information

In this tutorial, we develop an application to query switch information in more detail. The information that can be got from an OpenFlow switch is defined in the OpenFlow specification as follows.

* datapath ID
* buffer size of packets
* number of flow table
* capbility
* OpenFlow actions supported
* physical port information


## Get switch information

In order to get the information of an OpenFlow switch, you should send the features request message to it. 

```c
// create a features request message
buffer *message = create_features_request( get_transaction_id() );
// send the message
send_openflow_message( datapath_id, message );
// free the buffer
free_buffer( message );
```

When the message should be sent out? The answer is when the preparation of OpenFlow switch is OK. You can send the message inside the event handler function of switch_ready, which we have learned in the previous tutorial.

```c
static void
handle_switch_ready( uint64_t datapath_id, void *user_data ) {
  // create a features request message
  buffer *message = create_features_request( get_transaction_id() );
  // send the created message
  send_openflow_message( datapath_id, message );
  // free the buffer
  free_buffer( message );
}
```

To handle the reply of features request, we should create a features_reply event handler function. In the following example of a features_reply event handler function, all kinds of information is printed out by <tt>info()</tt> function.

```c
static void
handle_features_reply (
  uint64_t datapath_id,
  uint32_t transaction_id,
  uint32_t n_buffers,
  uint8_t n_tables,
  uint32_t capabilities,
  uint32_t actions,
  const list_element *phy_ports,
  void *user_data
) {
  info( "datapath_id: %#llx", datapath_id );
  info( "transaction_id: %#lx", transaction_id );
  info( "n_buffers: %lu", n_buffers );
  info( "n_tables: %u", n_tables );
  info( "capabilities: %lu", capabilities );
  info( "actions: %lu", actions );
  info( "#ports: %d", list_length_of( phy_ports ) );
}
```

In the above code, <tt>list\_length\_of</tt> is another standard function in Trema. It returns the number of elements.

The final code is as follows.

```c
#include "trema.h"


static void
handle_switch_ready( uint64_t datapath_id, void *user_data ) {
  buffer *message = create_features_request( get_transaction_id() );
  send_openflow_message( datapath_id, message );
  free_buffer( message );
}


static void
handle_features_reply (
  uint64_t datapath_id,
  uint32_t transaction_id,
  uint32_t n_buffers,
  uint8_t n_tables,
  uint32_t capabilities,
  uint32_t actions,
  const list_element *phy_ports,
  void *user_data
) {
  info( "datapath_id: %#llx", datapath_id );
  info( "transaction_id: %#lx", transaction_id );
  info( "n_buffers: %lu", n_buffers );
  info( "n_tables: %u", n_tables );
  info( "capabilities: %lu", capabilities );
  info( "actions: %lu", actions );
  info( "#ports: %d", list_length_of( phy_ports ) );
}


int
main( int argc, char *argv[] ) {
  init_trema( &argc, &argv );

  set_switch_ready_handler( handle_switch_ready, NULL );
  set_features_reply_handler( handle_features_reply, NULL );

  start_trema();

  return 0;
}
```


## Building and execution

OK, let us build and run it. 

```bash
% gcc -o features_request features_request.c `./trema-config --cflags --libs`
% ./trema
trema> vswitch { datapath_id "0xabc" }
trema> app { path "./features_request" }
trema> run
datapath_id: 0xabc
transaction_id: 0x27aa0001
n_buffers: 256
n_tables: 2
capabilities: 135
actions: 2047
#ports: 1
```

うまく仮想スイッチの情報を表示できました。ここでは、<tt>datapath_id</tt> が <tt>0xabc</tt> になっていることと、ポートの数はスイッチのコントロールポート 1 つだけであることに注目してください。


## Increase the number of ports

もうちょっと遊んでみましょう。スイッチのポートを増やし、表示されるスイッチ情報に反映されることを確認します。スイッチにポートを増やすには、次のようにあたらしくスイッチ <tt>0xdef</tt> を追加し、スイッチ間にリンクを張ります。リンクを張るには、次の link ディレクティブを使います。

```irb
trema> link スイッチ名1, スイッチ名2
```

さきほどのセッションに続けて、次のように入力します。

```irb
trema> vswitch { datapath_id "0xdef" }
trema> link "0xabc", "0xdef"  # スイッチ 0xabc と 0xdef にポートがひとつ追加される
```

実行すると、スイッチが 2 つになりポートの数もそれぞれ 2 つずつ (コントロールポート + スイッチ間接続のポート) になります。

```irb
trema> run
datapath_id: 0xdef
transaction_id: 0x7200002
n_buffers: 256
n_tables: 2
capabilities: 135
actions: 2047
#ports: 2  # ポートが 2 つになった
datapath_id: 0xabc
transaction_id: 0x7200001
n_buffers: 256
n_tables: 2
capabilities: 135
actions: 2047
#ports: 2  # ポートが 2 つになった
```




# Summary

このチュートリアルではスイッチの情報を取得する Trema アプリケーションを書きました。学んだことは次の 5 つです。

* スイッチに features request メッセージを送るとスイッチの情報を取得できる
* <tt>create\_features\_request()</tt> で features reqeust メッセージを作る
* <tt>send\_openflow\_message()</tt> で作ったメッセージを送る
* <tt>set\_features\_reply\_handler()</tt> で features reply メッセージのハンドラを登録
* <tt>link</tt> でスイッチ間にリンクを作ることができる
