In this example we're gonna show how to make a very simple state machine.

![tick-tock fsm](https://github.com/andreihu/asio-fsm/blob/master/docs/examples/tick-tock-fsm.png)
[Source code](https://github.com/andreihu/asio-fsm/tree/master/examples/tick_tock)

As it can be seen, this example is very simple, it's mainly about two states (+ a third technical one) where the state machine waits for an event which is delivered by a timer. When the machine enters a state, an asio::steady_timer is being initialized and after some time, the callback generates an event ("tick" or "tock", which triggers a state change.
