### Accessor  
NStateManager requires a state accessor function when instantiating a new state machine. This is simply a means for the state machine to find out the current state.
### Condition
In the context of NStateManager, conditions are functions that return a Boolean to determine if an action or state change should occur.
### Context  
Context is essentially the thing you're using NStateManager to manage the state of. It's defined by the argument passed into the StateMachine's T type parameter. In the following example, Sale is the context.
```C#
_stateMachine = new StateMachine<Sale, SaleState, SaleEvent>(
                stateAccessor: (sale) => sale.State
                ,stateMutator: (sale, state) => sale.State = state);
``` 
### Event  
Logically, an event is something that occurs in your solution that can trigger an action or state change in NStateManager. In practice, event, trigger, and trigger event are all used somewhat interchangeably to mean the same thing.
### Mutator  
NStateManager requires a state mutator action when instantiating a new state machine. This is simply a means for the state machine to update the state as needed.
### State  
State is the condition something is in at a particular time. Typically software solutions use state to define or adjust behavior. As an example, the result of a bank account withdrawal request will be different based on whether the account is in good standing versus being overdrawn.
### T  
In .Net, T is a typical name given to a type parameter for a class or method. NStateManager uses T to represent the type whose state is being managed. In the following example, T is the Sale type.
Context is essentially the thing you're using NStateManager to manage the state of. It's defined by the argument passed into the StateMachine's T type parameter. In the following example, Sale is the context.
```C#
_stateMachine = new StateMachine<Sale, SaleState, SaleEvent>(
                stateAccessor: (sale) => sale.State
                ,stateMutator: (sale, state) => sale.State = state);
``` 
### TRequest  
TRequest is another generic type parameter name. NStateManager uses TRequest to represent an optional parameter type. Those  optional parameters are typically requests to complete an action. In the following example, TRequest is Payment.
```C#
public class Payment
{
    public double Amount { get; }

    public Payment(double amount)
    {
        Amount = amount;
    }
}

_stateMachine.ConfigureState(SaleState.Open)
  .AddTriggerAction<Payment>(SaleEvent.Pay, (sale, payment) => {/* process payment */};
```
### TState  
TState is another generic type parameter name. NStateManager requires a TState argument for the type used for the possible states. In the following example, TState is SaleState. 
```C#
public enum SaleEvent { AddItem, Pay, ChangeGiven }
public enum SaleState { Open, ChangeDue, Complete }

_stateMachine = new StateMachine<Sale, SaleState, SaleEvent>(
                stateAccessor: (sale) => sale.State
                ,stateMutator: (sale, state) => sale.State = state);
```
### Trigger  
Logically, a trigger is something that causes a change. In practice, NStateManager uses event, trigger, and trigger event  interchangeably to mean something that can initiate an action or cause a state change.
### Trigger action  
A trigger action is an action that's taken when a trigger occurs. In the following example, we're defining the action to take when a payment is made while in the Open state.
```C#
_stateMachine.ConfigureState(SaleState.Open)
  .AddTriggerAction<Payment>(SaleEvent.Pay, (sale, payment) => {/* process payment */};
```
### Trigger event  
Logically, a trigger event is an event that can trigger an action or state change. In practice, NStateManager uses event, trigger, and trigger event  interchangeably to mean something that can initiate an action or cause a state change.
### TTrigger  
TTrigger is another generic type parameter name. NStateManager requires a TTrigger argument for the type used for the possible triggers. In the following example, TTrigger is SaleEvent. 
```C#
public enum SaleEvent { AddItem, Pay, ChangeGiven }
public enum SaleState { Open, ChangeDue, Complete }

_stateMachine = new StateMachine<Sale, SaleState, SaleEvent>(
                stateAccessor: (sale) => sale.State
                ,stateMutator: (sale, state) => sale.State = state);
```