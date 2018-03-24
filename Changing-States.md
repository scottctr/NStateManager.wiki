Most state transitions are defined when configuring states. The model is "How do I get to the next state from the current state?".

We'll use this sale state machine for all of the state transition examples.
```C#
_stateMachine = new StateMachine<Sale, SaleState, SaleEvent>(
   stateAccessor: (sale) => sale.State,
   stateMutator: (sale, state) => sale.State = state);
```
### Basic state transitions
Let's see how to transition the sale from the Open state to the Complete state when a customer pays
```C#
_stateMachine.ConfigureState(SaleState.Open)
  .AddTransition(trigger: SaleEvent.Pay, toState: SaleState.Complete);
```
* `_stateMachine.ConfigureState(SaleState.Open)` creates the Open state and returns an `IStateConfiguration`.
* `IStateConfiguration.AddTransition(trigger: SaleEvent.Pay, toState: SaleState.Complete)` tells the state machine to transition the sale to the `toState` (SaleState.Complete) when the `trigger` (SaleEvent.Pay) is fired.

### Conditional state transitions
In many cases, you'll need to check some condition before allowing the state to change. `addTransition` includes a `condition` parameter for this purpose. To demonstrate, let's add a condition to the previous transition that the sale's balance must be 0 before allowing it to move to the Complete state.
```C#
.AddTransition(trigger: SaleEvent.Pay, toState: SaleState.Complete. condition: sale.Balance == 0);
```

* Change state when a trigger event occurs
* Change state when a trigger event occurs, but only if one or more conditions are met
* Dynamically determine the next state
* final states
* optional parameters