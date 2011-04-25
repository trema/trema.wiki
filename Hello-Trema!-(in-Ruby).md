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

datapath\_id is a 64-bit number in hexadecimal format, you can assign any proper value to it as you like.

## Capturing switch connection events

Once a Trema program connects to an OpenFlow switch, the <tt>switch\_ready</tt> event is emitted; so that you can confirm the connection by setting the event handler for <tt>switch\_ready</tt> event. 

```ruby
class HelloController < Controller
  def switch_ready datapath_id
    info "Hello %#x from #{ ARGV[ 0 ] }!" % datapath_id
  end
end
```

The function <tt>info()</tt> prints out the <tt>datapath\_id</tt> which is got in the event handler <tt>switch\_ready</tt>.

## Execution

OK, let us run it. The execution method is the same as explained before.  

Please make sure the configure file named trema.conf and command trema lie in the same directory before running the program.

```bash
% ./trema run hello_trema.rb
Hello 0xabc from hello_trema.rb!  # # It can be terminated by Ctrl-c.
```

You can see the datapath\_id of the virtual switch is printed out correctly. We show how to use the datapath\_id to control a real OpenFlow switch later.

# Summary

In this tutorial, we have developed a program named "Hello trema!". It contains mandatory parts for all Trema applications. We have also created another program, and it prints out the datapath\_id correctly. What we learned is summarized as follows. 

* All of the Trema applications written in Ruby inherit from class Controller. 
* <tt>info()</tt> is used to print out messages.
* How to use <tt>vswitch</tt> to define a virtual switch in the Trema configure file <tt>trema.conf</tt>.
* How to define a event handler for <tt>switch\_ready</tt> event by invoking <tt>set\_switch\_ready\_handler()</tt> function.
