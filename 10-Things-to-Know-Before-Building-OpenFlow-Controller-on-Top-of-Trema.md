# 10 Things to Know Before Building OpenFlow Controller on Top of Trema - C language version

Mar. 5, 2013, Yasunobu Chiba - Part-time Developer, Trema Project

This document provides useful tips and typical mistakes when developing an OpenFlow controller based on Trema.

## 1. Do not block the main loop

Your callback functions (event handlers) are called as a part of the main loop (i.e. start_trema()).
If you block the main loop, the world is totally suspended.

## 2. send_openflow_message() does not send message actually

send_openflow_message() just pushes a given message to an appropriate send queue.
The send queue is automatically flushed inside the main loop.

## 3. libtrema is not fully thread-safe

The followings may be thread-safe but not guaranteed for all functions.

* buffer, doubly linked list, hash, linked list, log, match table, OpenFlow message, packet info, packet parser, stat, utility, wrapper

Very important to know that the OpenFlow application interface (e.g. send_openflow_message()) is NOT thread-safe.
Reconsider if you really need a multi-threaded application.

## 4. Call send_openflow_message() from main thread

Calling send_openflow_message() from threads other than a thread that start_trema() is running breaks the world.
Again, the OpenFlow application interface is NOT thread-safe.

## 5. Length of send queue is limited

The maximum length of send queue (for sending OpenFlow messages) is limited and fixed.
send_openflow_message() may return false if the send queue is full.
You should prepare for such situation and you may need to have your own send queue.

## 6. Three ways for calling your functions from the main loop

There are three ways for calling arbitrary functions from the main loop.

* set_external_callback() allows you to run an arbitrary function unconditionally
* add_timer_event_callback() and add_periodic_event_callback() allow you to run functions as timer callbacks
* set_fd_handler(), set_writable(), and set_readbale() allow you to run functions if any changes on a specified file descriptor are detected
    * You can use socket, timer fd, event fd, and etc.

## 7. Do not call flush_messenger()

flush_messenger() flushes all send queues and receive queues immediately and synchronously.
You may want to call it for sending queued messages immediately but calling it in an OpenFlow event
handler may recursively call the event handler!
Call only if you known how it works very well.

## 8. Event handlers may be called before switch ready

You may receive OpenFlow events from unknown switches that switch ready events have not been received.
Switch ready event is triggered when a features reply is received but OpenFlow protocol allows to
send any asynchronous events such as Packet-In before features request/reply exchange.

## 9. Build proper Ethernet frame

Build proper Ethernet frame before sending a frame with Packet-Out.
It should be equal to or greater than 60 octets (64 - FCS length). fill_ether_padding() helps you to fill padding.
It should also not be greater than the maximum frame length. The maximum frame length depends on your network environment.

## 10. start_trema() may call fork(2)

start_trema() calls fork(2) if your controller is to be daemonized.
Use caution if you call functions that may be affected by fork(2).
