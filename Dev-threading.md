Threading is a powerful tool that allows you to perform tasks in the background
while continuing execution of the main program. However, you have to be aware
of the dangers and requirements of threading to prevent weird and hard-to-trace
behavior resulting from concurrency. Most of this tutorial will be using
python's [threading module][thread] although we will also be using the `Queue`
class from the [Queue module][queue] because it is thread-safe.

## Race Conditions

If you're not careful, you can encounter race conditions when implementing
threading. These occur when python switches threads in the middle of an
operation and interrupts something the developer did not expect could be
interrupted. Read and write operations by themselves are mostly thread safe.
However, reading and then writing is usually not. For example let's say you have
a Sibyl plugin with an integer variable `num`:

```
# Initialization example
@botinit
def init(bot):
  bot.add_var(num,0)

# Chat command example
@botcmd(thread=True)
def example(bot,mess,args):

  # Thread-safe read followed by logic depending on the value of x
  # x = bot.num

  # Thread-safe write
  # bot.num = 5

  # Not thread-safe when taken together
  # x = bot.num
  # bot.num = x+1

  # Not thread-safe
  bot.num += 1
```

In the last example with `+=` we could also write it as `bot.num = bot.num+1`.
This is a problem, because it's possible another thread could change the value
of `bot.num` in between the read (right side of equals) and write (left side).
Here's a quick step-by-step of how this could happen:

```
 1) A user calls the example command in chat
 2) Sibyl spawns a new thread (we'll call it T1) and runs the command in it
 3) T1 reaches "bot.num += 1"
 4) T1 reads the value of bot.num and gets 3
 5) Another user calls the example command in chat, interrupting T1
 6) Sibyl spawns a new thread T2 and runs the command in it
 7) T2 reaches "bot.num += 1"
 8) T2 reads the value of bot.num and gets 3
 9) T2 adds 1 and stores bot.num to be 4
10) T2 exits
11) T1 resumes where it left off
12) T1 still has its old value for bot.num in its local scope which is 3
13) T1 adds 1 and stores bot.num to be 4
14) T1 exits
```

The end result is that, even though we started with `3` and incremented twice
with `bot.num += 1`, the final value isn't `5` as might be expected. Instead,
in this particular instance, it's `4`. It is your job to prevent things like
this from happening. What makes this annoying to debug is that the behavior
will be inconsistent; sometimes the end value will be `4` and sometimes it will
be `5` depending on exactly where in its execution the first thread is
interrupted. For this purpose, you can use python's `threading.Lock`,
`threading.Event`, and `Queue.Queue` classes.

## Using Locks

A very easy way to fix this issue is with the `threading.Lock` class. A `Lock`
basically allows you to protect variables from encountering race conditions.
When you call `Lock.acquire()` python waits until no other thread is using the
`Lock` and then continues. Once you are done using the protected variable, you
have to call `Lock.release()` so other threads can use the variable. As long as
every thread that accesses the variable respects its `Lock`, race conditions
are impossible because threads cannot perform `+=` while another thread is in
the middle of its own `+=`. They have to wait until the `Lock` is available,
which is only after the entire `+=` operation completes.

```
from threading import Lock

@botinit
def init(bot):
  bot.add_var(num,0)
  bot.add_var(num_lock,Lock())

@botcmd(thread=True)
def example(bot,mess,args):

  bot.num_lock.acquire()
  bot.num += 1
  bot.num_lock.release()
```

## Using Queues

If you need to work with a list from multiple threads, don't just use the
`list` type. Adding and removing items isn't thread-safe, so you can get race
conditions, for example where items are overwritten during an append. Instead,
use the `Queue.Queue` class which is thread-safe. This is how protocols such as
`sibyl_socket` and `sibyl_email` pass messages between threads. Both have a
separate thread that lives in the background, adding new messages to a `Queue`
as they arrive (asynchronously). When Sibyl is ready to process more messages,
the protocols synchronously fetch them from the `Queue`. 

## Exceptions

In python, separate threads have separate exception handling. This means that
an exception raised in a thread will never be seen by the main thread. More
specifically, an unhandled exception in a separate thread will only terminate
execution of that thread; the main thread will keep right on going, completely
unaware that the other thread just died. If you want your main thread to act on
an exception raised in another thread, you once again have to use some form of
message passing. Your main thread could periodically check the status of a
`threading.Event` object, or just check if a `Queue` has an item in it.

## Thread-Safe Commands

The following commands and objects in `SibylBot` are guaranteed thread-safe:

 - `del_cmd()`
 - `del_hook()`
 - `error()`
 - `get_protocol()`
 - `has_plugin()`
 - `log()`
 - `log_ex()`
 - `opt()`
 - `quit()`
 - `reboot()`
 - `reply()`
 - `send()`
 - `set_idle_freq()`
 - `which()`

The following are not guaranteed thread-safe in every situtation, but might
still be usable in a thread if you know what you're doing:

 - `conf`
 - `run_cmd()`

## Threading Example

Here we'll step through a small threading example that shows the advantages of
threading and how to handle the pitfalls correctly. Our goal is to take input
on the command line even while our program is executing other stuff in the
background. Without threading (or separate processes) this would be impossible;
you wouldn't be able to enter more text until the program finished processing
the previous text. We'll make a small, but representative, Sibyl instance via a
`Bot` class, send it messages on the command line, and monitor what it's doing
with a log file.

### BufferThread Class

First let's get right into threading. Our `Bot` will be running in the main
thread and interacting with our protocol, so we need a separate thread for user
input to make sure our bot's execution doesn't prevent the user from sending
messages. We'll call it `BufferThread`, since it's going to be effectively
buffering user input, and inherit from the `threading.Thread` class. We'll start
with initialising our new class.

```
from threading import Thread

class BufferThread(Thread):

  def __init__(self,proto):

    # we have to call the Thread class's __init__ method first
    super(BufferThread,self).__init__()

    # this setting means when the main thread exits, this one will too
    self.daemon = True

    # we'll need access to the "queue" and "num" variables from the protocol
    self.proto = proto

    # the protocol counts how many threads it's spawned in the "num" variable
    self.log = logging.getLogger('thread-'+str(self.proto.num))
```

Now we only have one more method to define in our `BufferThread` class, the
`run()` method. This is a special method from the `Thread` class that contains
our main execution code. We just need to get user input and add it to a queue.
Also, in the vein of emulating an actual Sibyl protocol, we'll simulate a
"disconnect" if the user presses enter without typing anything at the prompt.

```
DISCONNECT_STR = ''

  def run(self):

    # make it obvious on the command line when a new thread starts
    print ''

    while True:

      # get some text from the user, log it, and add it to the Queue
      s = raw_input('[thread %s] enter text: ' % self.proto.num)
      self.log.info('got text: "%s"' % s)
      self.proto.queue.put(s)

      # treat blank input as a disconnect and kill the thread
      if s==DISCONNECT_STR:
        break

    self.log.info('thread closing')
```

Now we'll make a protocol for our `Bot`, which will be similar but simplier
than a protocol you might write for Sibyl. Since we want to get user input on
the command line, our `ThreadProtocol` will have to spawn a `BufferThread` for
that purpose, which will put new messages from the user in a `Queue.Queue`.
Let's initialise our protocol and setup some variables.

### ThreadProtocol Class

```
import logging
from Queue import Queue

class ThreadProtocol(object):

  def __init__(self,bot):

    self.bot = bot
    self.log = logging.getLogger('protocol')
    self.connected = False

    # we'll keep track of our thread and how many total threads we've had
    self.thread = None
    self.queue = Queue()
    self.num = 0

  def is_connected(self):

    return self.connected
```

Like in a Sibyl protocol, we'll have a `connect()` method, which in our case
will spawn a new thread to listen for user input. In keeping with a real
protocol, we added a way to simulate a disconnect, namely if the user enters
nothing at the prompt. Note that we want to call `start()` on our thread
because it immediately returns. If we called `run()` on the thread, our program
would be stuck in that method (i.e. `run()` is "blocking" whereas `start()` is
"non-blocking") until it finished. Calling `start()` sets up a new thread and
then calls `run()` in that new thread so it doesn't block our main program.

```
from threading import enumerate as enum

  def connect(self):

    # increment our counter keeping track of how many threads we have
    self.num += 1

    # create a BufferThread and start it running in the background
    self.thread = BufferThread(self)
    self.thread.start()

    # update self.connected and log a message
    self.connected = True
    self.log.info('connected with thread-%s' % self.num)

    # here we'll list all running threads to help you follow what's going on
    self.log.info('all threads: %s' % [t.name for t in enum()])
```

The last method in our `ThreadProtocol` is `process()`, which our `Bot` will
call to get new messages. Again, our `BufferThread` will add messages to a
`Queue` in the background (called "asynchronously" because it is separate from
the main thread) and then our `Bot` will retrieve messages by calling
`process()` when it's ready for them. One more important note, our `Bot`
detects a "disconnect" when our protocol raises an exception. However, as
stated in the [Exceptions section](#exceptions), we can't just raise it from
our `BufferThread` because the `Bot` would never see it. Instead we have to
handle it separately in the `BufferThread` (where the thread quits) and in our
`ThreadProtocol` (where we will actually raise an exception). One final note,
in a real protocol we would want the `process()` method to handle all messages
before returning, e.g. `while not self.queue.empty():` but for this tutorial I
think having it do one message and then return is more informative about
threading.

```
  def process(self):

    # if there are not messages waiting just return
    if self.queue.empty():
      return

    self.log.info('%s messages waiting' % self.queue.qsize())
    msg = self.queue.get()

    # check if a "disconnect" occured and notify the Bot
    if msg==DISCONNECT_STR:
      self.connected = False
      self.log.error('got disconnect msg')
      raise Disconnected

    # send the message to the Bot
    self.bot._cb_message(msg)
```

### Disconnected Exception

Currently `Disconnected` is undefined, so let's make our own custom exception.
You can do fancier things with these, but for most purposes just sub-classing
`Exception` is good enough.

```
class Disconnected(Exception):
  pass
```

### Bot Class

Finally, we need to write our `Bot` class. As usual, we'll begin with the
`__init__()` method. All we really need to do here is create a `ThreadProtocol`.

```
class Bot(object):

  def __init__(self):

    self.protocol = ThreadProtocol(self)

    # this log formatting is just copied from Sibyl
    logging.basicConfig(filename='thread.log',filemode='w',level=logging.DEBUG,
        format='%(asctime).19s | %(name)-8.8s | %(levelname).3s | %(message)s')
    self.log = logging.getLogger('bot')
```

Now our `Bot` needs a run method, which we'll call `run_forever()`. To stop the
program the user can do a keyboard interrupt (normally `Ctrl+C`) which we'll
catch to shutdown the `Bot` cleanly (doesn't matter too much in this case, but
if this was more than a learning example it would). To make the loops and logic
easier to follow at a glance, we'll be writing a second function called
`serve()`.

```
import time,traceback

  def run_forever(self):

    self.log.info('starting')

    # catch all exceptions and log them
    try:
      while True:
        self.serve()

    # catch Ctrl+C
    except KeyboardInterrupt:
      self.log.info('shutting down by KeyboardInterrupt')

    except BaseException as e:
      self.log.critical('Unhandled: %s' % e.__class__.__name__)
      self.log.debug(traceback.format_exc(e))

  def serve(self):

    # here we'll catch Disconnected and try to reconnect
    try:

      if not self.protocol.is_connected():
        self.protocol.connect()

      # process messages
      self.protocol.process()

      # idle for a second so we don't eat all the CPU
      time.sleep(1)

    except Disconnected:
      self.log.error('disconnected')
      self.log.info('reconnecting in 5 sec')
      time.sleep(5)
```

Next we'll write the `_cb_message()` function ("cb" is short for "callback").
This is how our protocol will give messages to the bot for processing. In our
case we're just going to log the message and call another function that will
idle for a few seconds to help demonstrate how threading works. This will
simulate a chat command that takes a long time to execute.

```
import time

  def _cb_message(self,msg):

    self.log.info('got msg: "%s"' % msg)
    self.log.info('Running takes_forever()')
    self.takes_forever()

  def takes_forever(self):

    # just idle for 5 seconds to help demonstrate threadiness
    time.sleep(5)
    self.log.info('Done running takes_forever()')
```

The last thing we're going to do in our `Bot` is have it log `CHIME!` once a
minute at `:00` seconds. This will be instructive because our `chime()`
function will not be threaded. That means it could be delayed by
`takes_forever()` and in the log you might see `CHIME!` a few seconds after
`:00`. Ideally our `chime()` function would be called once a second since we
have `time.sleep(1)` in our bot's main loop and in such a case we could just
check if the current time is an even minute with `:00` seconds, but that's not
guaranteed here because of the reasons mentioned above. We could also solve
this problem by threading, since `chime()` would then not have to wait for
`takes_forever()` to finish, but that's less instructive in this case. We need
to add some new lines to `__init__()` and `serve()` as well.

```
class Bot(object):

  # we need to add a new variable in the __init__() method
  def __init__(self):

    # this can go anywhere in __init__()
    self.next_chime = 0

  # we also need to call chime() in the main loop
  def serve(self):

      # this should go right after "self.protocol.process()"
      self.chime()

  def chime(self):

    t = time.time()

    # only chime once a minute
    if t<self.next_chime:
      return

    # don't chime when the bot first starts and next_chime=0
    if self.next_chime:
      self.log.debug('CHIME!')

    # set next_chime to be the next time :00 happens
    self.next_chime = 60*int(t/60)+60
```

### Main Method

If you wanted, you could open the python interpreter, import `Bot`, and start
it from there; but for convenience let's make our script executable from the
command line. To be smart about it, we'll add a check so that you can still
import `Bot` if you want to. Near the top we'll put:

```
def main():

  # create a bot and run forever
  bot = Bot()
  bot.run_forever()
```

And then the very last thing in our script will be:

```
if __name__=='__main__':
  main()
```

### Putting It All Together

For ease of use, here are all the imports collected into a single block. Best
practice is to put all imports at the top of your script.

```
import logging,time,traceback
from threading import enumerate as enum
from threading import Thread
from Queue import Queue

DISCONNECT_STR = ''
```

Now just run the file you've been working on (e.g. `python thread.py`), or run
the inluded file `example/thread.py`, and keep an eye on the log file. On linux
you can do `tail -f thead.log` to watch a file as it is updated.

 - The log file `thread.log` will be in the same directory as the script you run
 - About every minute at `:00` you will see `CHIME!` logged
 - Pressing enter at the prompt without entering text simulates a disconnect
 - After a disconnect you'll have to wait a bit for the prompt to reappear before sending more
 - Otherwise you can send as many messages as fast as you want because of the threading
 - To end the program just do `Ctrl+C` or the equivalent on your OS

First send a single message and follow what happens in the log file. Here's a
step-by-step of what's happening:

 1. The bot is sitting in the `run_forever()` loop
 2. You enter some text at the prompt and press enter
 3. The `BufferThread` adds your message to the `Queue`
 4. The bot finishes `time.sleep(1)` and calls `process()` on the `ThreadProtocol`
 5. The `ThreadProtocol` sees a message in the `Queue` and calls `_cb_message()`
 6. The `Bot` calls `takes_forever()` and gets "stuck" for 5 seconds
 7. The bot calls `chime()`
 8. The bot is back to `time.sleep(1)` and the whole process is ready to start again

Now send a few messages right after each other. To help you follow what's going
on, I recommend entering `ONE`, `TWO`, and `THREE` at the prompt. Check the log
and note that you can enter messages even when the bot is stuck in
`takes_forever()`. If we didn't use threading, after you pressed enter to send
some text, the next prompt wouldn't appear until the bot was competely done
processing that message (in this case about 5 seconds later).

Again, note that `chime()` isn't using threading, so unlike sending text at the
prompt, `chime()` can be delayed by `takes_forever()`. Send a message or two as
the seconds on your computer clock are around `:59`. You'll see that `CHIME!`
appears later than intended because it isn't threaded and got held up by the
bot doing other things.

Finally, press enter at the prompt without typing anything. This simulates a
disconnect and ends the current `BufferThread`. Once the `Bot` is finished
processing any queued messages, it will catch the `Disconnected` exception
raised by the `ThreadProtocol` and reconnect. You'll be able to see this easily
because a new thread will be spawned, and the number in the log and the prompt
will change. Note that you won't be able to enter any new text until the bot
finally reconnects and a new prompt appears.

To test your comprehension, try commenting every line in `example/thread.py`. If
you really know what the code is doing, you should be able to write informative
comments that can explain it to another programmer.

 [thread]: https://docs.python.org/2/library/threading.html
 [queue]: https://docs.python.org/2/library/queue.html
