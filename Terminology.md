### Accessor  
NStateManager requires a state accessor function when instantiating a new state machine. This is simply a means for the state machine to find out the current state.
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

### T  

### TRequest  

### TState  

### Trigger  

### Trigger action  

### Trigger event  

### TTrigger  
