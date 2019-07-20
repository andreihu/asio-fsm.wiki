In this example we're gonna show how to make a very simple state machine.

![tick-tock fsm](https://github.com/andreihu/asio-fsm/blob/master/docs/examples/tick-tock-fsm.png)

As it can be seen, this example is very simple, it's mainly about two states ("ticked" and "tocked") and a third technical one (completed). In "ticked" and "tocked" states the machine waits for an event which is delivered by a timer. When the machine enters a state, an asio::steady_timer is being initialized and after some time, the callback generates an event ("tick" or "tock"), which triggers a state change.

## State implementation

Let's see the implementation for the "ticked" state:

```
class ticked : public afsm::state<tock, terminated> {
public:
    ticked(asio::io_service& io) :
        state(io),
        timer(io)
    {}

    virtual void on_enter() override {
        timer.expires_from_now(std::chrono::seconds(3));
        timer.async_wait(track([this](const std::error_code& ec) {
            ec ? complete<terminated>(ec) : complete<tock>();
        }));
    }

    virtual void cancel() override {
        complete<terminated>();
        timer.cancel();
    }
private:
    asio::steady_timer timer;
};
```

Remarks:
- States doesn't have to be copyable or moveable.
- It's not required for states to be inherited from afsm::state (it's recommended though), this is just an implementation helper. Later on we'll describe what do we expect from a state <TODO: link>.
- Async operations which are starting when the state is entered has to be put into the on_enter() method.
- Since the current state will be destroyed when state change happens, it's strongly advised that callbacks should be wrapped with the track() function. This ensures that all pending async operations have been completed, when the event is fed to the state machine.
- The cancel() method should at any time cancel all pending operations.

Implementation of the tocked event is almost the same as this one (eventually this could be templatized to avoid repetition).

## Running the example

Running the example first dumps the state machine transition diagram (more on this later). And then we can see that state changes happen every 3 seconds. Sending SIGINT to the process gracefully terminates the state machine.

```
# build/bin/tick_tock
digraph {
node [shape="rectangle"]
completed [shape="ellipse"]
"ticked" -> "tocked" [label="tock"]
"ticked" -> "completed" [label="terminated"]
"tocked" -> "ticked" [label="tick"]
"tocked" -> "completed" [label="terminated"]
}
[2019-07-20 13:05:08.837]: 'ticked' state entered
[2019-07-20 13:05:11.838]: 'tocked' state entered
[2019-07-20 13:05:14.840]: 'ticked' state entered
[2019-07-20 13:05:17.840]: 'tocked' state entered
[2019-07-20 13:05:20.843]: 'ticked' state entered
^C[2019-07-20 13:05:22.558]: got SIGINT, exiting
[2019-07-20 13:05:22.558]: client done
```

For further info, please look at the [source code](https://github.com/andreihu/asio-fsm/tree/master/examples/tick_tock)

