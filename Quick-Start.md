Let's create a state machine to manage a sale of a simple point-of-sale (POS) system. Here are our requirements:
1. Sales start in an Open state and stay there as items are added
2. When a payment is made, the state will change to 

 We'll start simple and add in some complexity as we go. Not all details will be included here, but you can get the complete solution in the [Sale.Console example](https://github.com/scottctr/NStateManager/blob/master/Examples/NStateManager.Example.Sale.Console).

In the first version of our POS, we'll only be able to add items to our sale and pay for them. Sales will start in an Open state and then move to a Complete state once fully paid for.

![POSv1](https://github.com/scottctr/NStateManager/blob/master/Examples/NStateManager.Example.Sale.Console/POSv1.png)

You can use any IComparable to represent your states, but we'll use an enum for this example.
```C#
public enum SaleState { Open, Complete }
```

The state machine needs to be involved in the actions that can affect the state of the object being managed. NStateManager calls the actions that may affect state *Triggers* _(I actually interchange the words event and trigger frequently to mean the same thing)_. A *Trigger Action* is an action you configure so the state machine can execute it each time the trigger event occurs. You'll see how the triggers, trigger actions, and state changes tie together as we work through the example.

Since the system only allows adding items to the sale and paying, we'll use an enum to represent those events.
```C#
public enum SaleEvent { AddItem, Pay }
```

## Create and configure a StateMachine 
With the states and events defined, we can create and configure our state machine.
```C#
_stateMachine = new StateMachine<Sale, SaleState, SaleEvent>(
  stateAccessor: (sale) => sale.State
  ,stateMutator: (sale, state) => sale.State = state);
```

Notice the 3 generic types defined with our `StateMachine`
1. [Sale](https://github.com/scottctr/NStateManager/blob/master/Examples/NStateManager.Example.Sale.Console/Sale.cs) (`T`) is the type of objects being managed
2. SaleState (`TState`) is the type used for the possible states. (NOTE: Must be IComparable)
3. SaleEvent (`TTrigger`) is the type used for the triggers (i.e. events) that can lead to a change in state.

There are 2 parameters required by the constructor:
- `stateAccessor` is a function to get the current state of an object
- `stateMutator` is an action to set the state when it's updated

### Configure states
Now that we have a state machine, let's configure it -- starting with the Open state.
```C#
_stateMachine.ConfigureState(SaleState.Open)
  .AddTriggerAction<SaleItem>(SaleEvent.AddItem, (sale, saleItem) => {
      sale.AddItem(saleItem);
      Output.WriteLine($"{saleItem.Name} added for {saleItem.Price:C}. Balance {sale.Balance:C}"); })
  .AddTriggerAction<Payment>(SaleEvent.Pay, (sale, payment) => {
      sale.AddPayment(payment);
      Output.WriteLine($"Payment of {payment.Amount:C} added. Balance {sale.Balance:C}"); })
  .AddTransition(SaleEvent.Pay, SaleState.Complete, sale => sale.Balance == 0);
```

`AddTriggerAction` tells the state machine what action to perform when an event occurs.
1. When initiating the addition of an item to the sale, it's added to the sale and a summary is printed. We use `AddTriggerAction` overload with a `TRequest` so we can specify that a SaleItem is required to process this trigger action.
2. When initiating a payment, it's added to the sale and a summary is printed. A Payment is requierd to process this trigger action.

`AddTransition` defines when to transition to a new state. Our example transitions from Open to Complete if the payment causes the sale's balance to go to 0.

We used `StateConfiguration.AddTriggerAction` on the Open state so the `action` will only occur for the AddItem and Pay events if the sale is in the Open state. Use `StateMachine.AddTriggerAction` to execute an actions across all states. In a latter version, we'll have a trigger action to cancel a sale, which will be on the `StateMachine` and not include a `TRequest`.

That does it for the Open state, so let's consider the Complete state. Complete is the final state in this version, so there's nothing to configure. We don't want to take any further actions or transition to any other states. For completeness and to see another feature, let's print a message when a sale enters the Complete state.
```C#
_stateMachine.ConfigureState(SaleState.Complete).AddEntryAction(_ => Output.WriteLine("Sale is complete"));
```

`AddEntryAction` allows you to define an action to take when an object enters a state. Here, we're just printing a message to confirm the sale made it to the Complete state. 

## Use the configured StateMachine
Our state machine is fully configured for our current requirements, so let's see how to use it.
```C#
public static void AddItem(Sale sale, SaleItem saleItem)
{ 
  _stateMachine.FireTrigger(sale, SaleEvent.AddItem, saleItem); 
}

public static void AddPayment(Sale sale, Payment payment)
{ 
  _stateMachine.FireTrigger(sale, SaleEvent.Pay, payment);
}
```

`StateMachine.FireTrigger` is how it all comes together. The first parameter is the managed object. The second parameter is the trigger (or event) that's occuring. And the third parameter is the details of the event that's occuring. Note that you will not use the third parameter if you didn't define a parameter type (`TRequest`) on the associated call to `AddTriggerAction`. You'll also see that I've wrapped the FireTrigger calls in methods on a static class to expose the state machine to our application.

Now let's create a simple test case and look at the output.
```C#
static void Main(string[] args)
{
  var sale = new Sale();
  SaleStateMachine.AddItem(sale, new SaleItem("SodaPop", 1.00));
  SaleStateMachine.AddItem(sale, new SaleItem("Chips", 1.00));
  SaleStateMachine.AddPayment(sale, new Payment(2.00));
  //We should be in Complete state here, so the following actions should be ignored
  SaleStateMachine.AddItem(sale, new SaleItem("Magazine", 3.00));
  SaleStateMachine.AddItem(sale, new SaleItem("Fuel", 10.00));
}
```
```
SodaPop added for $1.00. Balance $1.00
Chips added for $1.00. Balance $2.00
Payment of $2.00 added. Balance $0.00
Sale is complete
```

The output confirms our configuration was correct:
1. Added a Soda and chips to give us a balance of $2.00
2. Made a payment of $2.00 to bring the balance $0
3. Sale state transitioned to the Complete state