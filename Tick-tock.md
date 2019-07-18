In this example we're gonna show how to make a very simple state machine.

![tick-tock fsm](https://github.com/andreihu/asio-fsm/blob/master/docs/examples/tick-tock-fsm.png)

As it can be seen, this example is very simple, it's mainly about two states ("ticked" and "tocked") and a third technical one (completed). In "ticked" and "tocked" states the machine waits for an event which is delivered by a timer. When the machine enters a state, an asio::steady_timer is being initialized and after some time, the callback generates an event ("tick" or "tock"), which triggers a state change.

For further info, please look at the [source code](https://github.com/andreihu/asio-fsm/tree/master/examples/tick_tock)

