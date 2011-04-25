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

The correct information of virtual swicth is shown as above, the <tt>datapath_id</tt> should be <tt>0xabc</tt>. 
Please note that the number of port is 1 and the port is used by OpenFlow controller. 

## Increasing the number of ports

Let us have more fun! First, increase the port number and confirm the information from the newly added port. As following code shows, we first add a switch <tt>0xdef</tt>. 

```irb
trema> link switch_name_1, switch_name_2
```

Then we connect the previous switch with the new one. The connection is completed by command link.

```irb
trema> vswitch { datapath_id "0xdef" }
trema> link "0xabc", "0xdef"  # switch 0xabc is connected to a port of switch 0xdef
```

When the above line is executed, each switch consists of two ports: one is connected to the controller and other is connected the switch.

```irb
trema> run
datapath_id: 0xdef
transaction_id: 0x7200002
n_buffers: 256
n_tables: 2
capabilities: 135
actions: 2047
#ports: 2  # it has 2 ports
datapath_id: 0xabc
transaction_id: 0x7200001
n_buffers: 256
n_tables: 2
capabilities: 135
actions: 2047
#ports: 2   # it has 2 ports
```




# Summary

In this tutorial, we have developed an application to query the information of an OpenFlow switch.What we learned is summarized as follows. 

* In order to get the information of an OpenFlow switch, you should send features request message first 
* <tt>create\_features\_request()</tt> is in charge of creating features reqeust message
* <tt>send\_openflow\_message()</tt> is used to send messages
* <tt>set\_features\_reply\_handler()</tt> is in charge of registering the handler of features reply message
* How to use <tt>link</tt> to create a link between switches
