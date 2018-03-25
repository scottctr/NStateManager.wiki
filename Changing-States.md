State transitions are defined when configuring states. For each state, you define the conditions under which the context should move to another state. Any final states, will not define any state transitions since, by definition, there won't be any additional state transitions from final states.

We'll use this sale state machine for most of the state transition examples.
```C#
_stateMachine = new StateMachine<Sale, SaleState, SaleEvent>(
   stateAccessor: (sale) => sale.State,
   stateMutator: (sale, state) => sale.State = state);
```
## Basic state transitions
Let's see how to transition the sale from the Open state to the Complete state when a customer pays
```C#
_stateMachine.ConfigureState(SaleState.Open)
  .AddTransition(trigger: SaleEvent.Pay, toState: SaleState.Complete);
```
* `_stateMachine.ConfigureState(SaleState.Open)` creates the Open state and returns an `IStateConfiguration`.
* `IStateConfiguration.AddTransition(trigger: SaleEvent.Pay, toState: SaleState.Complete)` tells the state machine to transition the sale to the `toState` (SaleState.Complete) when the `trigger` (SaleEvent.Pay) is fired.

## Conditional state transitions
In many cases, you'll need to check some condition before allowing the state to change. `addTransition` includes a `condition` parameter that takes a function returning a Boolean value for this purpose. To demonstrate, let's add a condition to the previous transition that the sale's balance must be 0 before allowing it to move to the Complete state.
```C#
.AddTransition(trigger: SaleEvent.Pay, toState: SaleState.Complete, condition: sale.Balance == 0);
```
## Other optional parameters
`AddTransition` includes a couple more additional parameters.
### Name
**name** is any name you want to assign to the transition. The name is included with the `StateTransitionResult` that's returned from `StateMachine.FireTrigger` and in the `StateMachine.RegisterOnTransitionedAction` action. Knowing this can be important when there are multiple transitions with the same `toState`.
### Priority
**priority** determines the order in which transitions should be executed within each state configuration. Priority isn't required because the transition conditions should all be mutually exclusive, but it's available as a safety net since NStateManager executes the transitions sequentially and stops when the first one is successful. You may also be able to prioritize your transitions to increase performance if you give the most likely transitions a lower priority and the most expensive transitions a higher priority.

## Automatic state transitions
There are a couple of scenarios where you may want state to change that doesn't require a new trigger event.
### Automatic state forward
Sticking with our sales example, we could have a CardProcessing state that automatically transitions to Complete if the card payment is approved. Let's update our sale events and states and see what that might look like.
```C#
public enum SaleEvent { AddItem, CashPayment, CardPayment, ChangeGiven }
public enum SaleState { Open, CardProcessing, ChangeDue, Complete }

//Configure the Open state to transition to the CardProcessing state when a CardPayment is received
_stateMachine.ConfigureState(SaleState.Open)
  .AddTransition<CardPayment>(trigger: SaleEvent.CardPayment, toState: SaleState.CardProcessing);

//Configure the CardProcessing state to send the card payment to the processor and then transition to
//...Complete state if the card payment was successful and Balance is now 0
//...back to Open state if card payment wasn't success
_stateMachine.ConfigureState(SaleState.CardProcessing)
  .AddEntryAction<CardPayment>((sale, cardPayment) => {/* send to processor and apply to sale */ })
  .AddAutoTransition(toState: SaleState.Complete, condition: sale => sale.Balance == 0)
  .AddAutoTransition(toState: SaleState.Open, condition: sale => sale.Balance != 0);
```
The key here is that after the CardProcessing state's EntryAction completes, the state will automatically be transitioned to Complete or Open depending on if the card processing was successful and the balance went to 0. Those automatic transitions are defined with the calls to `IStateConfiguration.AddAutoTransition`.
### Automatic state fallback
This is similar to automatic state forwarding, but it falls back to the previous state instead of advancing to a new state. Let's use a different context for this example. Assume we're managing a character for a game. Our character can walk, run, and jump. When the character is walking and finds a puddle, we want it to jump over the puddle and then continue walking
```C#
```


* Dynamically determine the next state
* final states
* optional parameters
### Dynamically selecting the next state
