Let's create a state machine to manage a sale from a simple point-of-sale (POS) system. The state machine code is actually quite brief, but we'll take time to explain what's going on to help you use NStateManager for your own projects.

Let's jump in. Here are the requirements for managing our sales:

![POSv1](https://github.com/scottctr/NStateManager/blob/master/Examples/NStateManager.Example.Sale.Console/POSv2.png)

1. Sales start in an Open state and stay there as items are added
2. When a payment is made, the state may
   * stay in Open if the amount is less than the balance
   * move to Complete if the amount is equal to the balance
   * move to ChangeDue if the amount is greater than the balance
3. When change is given the state moves from ChangeDue to Complete
4. Log a message each time a sale changes state.

## Preliminaries
Before setting up the state machine, we need to get a few things in place first
1. Classes to represent our business entities: sale, sale item, and payment.
2. Something to represent each of the sale's states. 
3. Something to represent a sale's trigger events.

### Sale classes
Here are some simple sale, sale item, and payment classes that will meet our needs. Feel free to just copy them to your own solution.
```C#
public class Sale
{
    public double Balance { get; private set; }
    public List<SaleItem> Items { get; } = new List<SaleItem>();
    public List<Payment> Payments { get; } = new List<Payment>();
    public SaleState State { get; set; }
    public int SaleID { get; }

    public Sale(int saleID)
    {
       SaleID = saleID;
    }

    public void AddItem(SaleItem item)
    {
       Items.Add(item);
       updateBalance();
    }

    public void AddPayment(Payment payment)
    {
       Payments.Add(payment);
       updateBalance();
    }

    public void ReturnChange()
    {
        AddPayment(new Payment(Balance));
    }

    private void updateBalance()
    {
        Balance = Items.Sum(item => item.Price) - Payments.Sum(payment => payment.Amount);
    }
}

public class SaleItem
{
    public string Name { get; }
    public double Price { get; }

    public SaleItem(string name, double price)
    {
        Name = name;
        Price = price;
    }
}

public class Payment
{
    public double Amount { get; }

    public Payment(double amount)
    {
        Amount = amount;
    }
}
```
### States
You can use any IComparable class to represent your states, but we'll use an enum.
```C#
public enum SaleState { Open, ChangeDue, Complete }
```
### Triggers
NStateManager calls the events that may affect state **Triggers** _(I actually interchange the words *event* and *trigger* frequently to mean the same thing)_. Triggers can be virtually any type of class, but we'll use another enum.
```C#
public enum SaleEvent { AddItem, Pay, ChangeGiven }
```
## State Machine
With the preliminaries out of the way, let's look at how to define and configure a state machine.

### Defining the StateMachine 
Let's define our state machine and explore the various pieces.
```C#
_stateMachine = new StateMachine<Sale, SaleState, SaleEvent>(
  stateAccessor: (sale) => sale.State,
  stateMutator: (sale, state) => sale.State = state);
```
First, notice the 3 generic types defined with our `StateMachine`
1. **Sale** (`T`) is the type of object being managed.
2. **SaleState** (`TState`) is the IComparable type used for the possible states.
3. **SaleEvent** (`TTrigger`) is the type used for the triggers (i.e. events) that can lead to a change in state.

Second, you see there are 2 parameters required by the constructor:
- `stateAccessor` is a function to get the current state of an object
- `stateMutator` is an action to set the state when it's updated

### Configure states
Now that we've created the state machine, let's configure it -- starting with the Open state.
```C#
_stateMachine.ConfigureState(SaleState.Open)
  .AddTriggerAction<SaleItem>(SaleEvent.AddItem, (sale, saleItem) =>
    {
        sale.AddItem(saleItem);
        Output.WriteLine($"Adding {saleItem.Name} for {saleItem.Price:C}. {getSaleStatus(sale)}");
    })
  .AddTriggerAction<Payment>(SaleEvent.Pay, (sale, payment) =>
    {
       sale.AddPayment(payment);
       Output.WriteLine($"Adding payment of {payment.Amount:C}. {getSaleStatus(sale)}");
    })
  .AddTransition(SaleEvent.Pay, SaleState.ChangeDue, sale => sale.Balance < 0, "Open2ChangeDue", priority: 1)
  .AddTransition(SaleEvent.Pay, SaleState.Complete, sale => Math.Abs(sale.Balance) < .005, "Open2Complete", priority: 2);
```
We've introduced a lot of stuff here that we'll break down, but I want to highlight a key state management concept first --  _state and behavior must be interwoven for proper execution of either of them_. In other words, state is a result of behavior and behavior is frequently based on current state. Because of this, you'll see that configuring a state includes defining the action to take when a trigger occurs (**trigger action**) and when to **transition** to a new state.

`ConfigureState` is how you add a new state to the state machine. The call to `ConfigureState` returns an implementation of an `IStateConfiguration` that's used to configure the new state. You'll also notice that each `IStateConfiguration` method returns the same state configuration object to provide a fluent interface.

`AddTriggerAction` tells the state machine what action to perform when a trigger occurs. In the first case above, we define how to handle adding a new item to the sale. `SaleEvent.AddItem` is the trigger for adding an item. We're using a lambda expression as the action to take each time the trigger occurs. Also note that this call to `AddTriggerAction` includes an optional type argument (`TRequest`) of `SaleItem`. Including the type argument requires that later calls to `StateMachine.FireTrigger` for the AddItem event include an instance of a `SaleItem` and also makes that instance of the `SaleItem` available to the action defined here.

The second call to `AddTriggerAction` defines how to handle adding a payment and follows the same pattern as the first one, so nothing new here.

`AddTransition` defines when to transition to a new state. The first call to `AddTransition` says that when the `SaleEvent.Pay` trigger occurs, the sale should transition to the `ChangeDue` state _if the balance is now less than 0_ (meaning the customer over paid). **Open2ChangeDue** is the name for this transition and **1** is the priority for this transition. More on priority in a moment.

The second call to `AddTransition` defines another possible transition for the `SaleEvent.Pay` trigger, but here the sale transitions to `ChangeDue` if the balance becomes 0. The name of this transition is **Open2Complete** and the **priority** is 2. Ideally the transition conditions are all mutually exclusive, but NStateManager test the transition conditions in priority as a safety net. It's also important to note that the transition conditions are evaluated after all of the trigger actions.

That does it for the Open state so let's look at the ChangeDue state.
```C#
_stateMachine.ConfigureState(SaleState.ChangeDue)
  .AddTriggerAction<Payment>(SaleEvent.ChangeGiven, (sale, payment) =>
    {
       sale.ReturnChange();
       Output.WriteLine($"Returning change of {payment.Amount:C}. {getSaleStatus(sale)}");
    })
  .AddTransition(SaleEvent.ChangeGiven, SaleState.Complete);
```
Hopefully, this looks somewhat familiar after walking through the Open state, but I will highlight a couple of things. Since the only action allowed in the ChangeDue state is `ChangeGiven`, we only have 1 trigger action and 1 transition. The trigger action follows the same pattern as the first 2 we looked at, but I have cheated here and used the Payment class to represent the change details. Since the Payment will have a negative amount, the math works and keeps things a bit simpler for example purposes.

The call to `AddTransition` here is much like the previous 2 we looked at, but there is one significant difference -- it doesn't include a condition. This means that a sale in the ChangeDue state will always go to Complete when change is given. This is because I've coded the change logic to always return the exact amount due.

Side Note: We're only using simple transitions in this example. Take some time to explore the [other transition options](https://github.com/scottctr/NStateManager/wiki/Transitioning-to-a-new-state) to see how to best meet your own requirements.

We haven't configured the `Completed` state, but we actually don't need to. Since `Complete` is a final state, we won't take action on any triggers or transition to any other states once the sale is completed.

### State Machine vs. State Configuration
Another requirement is to log each time a sale changes state. There are a couple of options to address this. We could use the `IStateConfiguration.AddEntryAction` to log each time a sale enters a new state, but that would require duplicating code for each state. The better option is to use `StateMachine.RegisterOnTransitionedEvent` to handle all state transitions across the whole state machine.
```C#
_stateMachine.RegisterOnTransitionedEvent((sale, transitionDetails) 
  => Output.WriteLine($"Sale {sale.SaleID} transitioned from {transitionDetails.PreviousState} to {transitionDetails.CurrentState}."));
```
The action for `RegisterOnTransitionedEvent` provides the context (i.e Sale in our case) and the [details of the transition](https://github.com/scottctr/NStateManager/blob/master/Source/NStateManager/StateTransitionResult.cs) that caused the state to transition.

I'll also mention another area where there's a choice between using the StateMachine and State functionality -- trigger actions. StateMachine has an AddTransitionAction similar to the one used above for the state configurations. Our actions were state-specific, but if we wanted to use similar actions for triggers in any state, we could use the `StateMachine.AddTransactionAction` to prevent duplicating code.

## Using the state machine
Our state machine is fully configured for our current requirements, so let's see how to use it.
```C#
//Add an item to a sale
_stateMachine.FireTrigger(sale, SaleEvent.AddItem, saleItem); 

//Add a payment to a sale
_stateMachine.FireTrigger(sale, SaleEvent.Pay, payment);

//Give the customer their change
_stateMachine.FireTrigger(sale, SaleEvent.ChangeGiven, payment);
```
`StateMachine.FireTrigger` is how it all comes together. The first parameter is the managed object. The second parameter is the trigger (or event) that's occurring. And the third parameter is the details of the event that's occurring. Note that you will not use the third parameter if you didn't define a parameter type (`TRequest`) on the associated call to `AddTriggerAction`. 

### Testing it out
I've wrapped all of the code above in a class to make it easier to access. The following test code is based on that code, which you can find here.

I've wrapped the FireTrigger calls in methods on a static class to expose the state machine to our application. You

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

Not all details will be included here, but you can get the complete solution in the [Sale.Console example](https://github.com/scottctr/NStateManager/blob/master/Examples/NStateManager.Example.Sale.Console).
