You can configure your states to execute an action when an event occurs. Managing your actions through NStateManager will help manage the association between behavior and state in your solution. 

Here's an example of sending a notification when a sale is cancelled in the Open state.
```C#
_stateMachine.ConfigureState(SaleState.Open)
  .AddTriggerAction(SaleEvent.SaleCancelled, SendCancelNotification);
```
##Parameterized Event Actions
Many times you'll need parameters to execute your event actions. Here's an example of adding items to a sale that requires a SaleItem to describe the item being added.
```C#
_stateMachine.ConfigureState(SaleState.Open)
  .AddTriggerAction<SaleItem>(SaleEvent.AddItem, (sale, saleItem) => { sale.AddItem(saleItem); })
```
When your trigger actions include parameters, you'll have to provide the parameter when calling FireTrigger for that event. Here's a sample FireTrigger for the AddItem trigger above.
```C#
var saleItem = new SaleItem("Magazine", 2.99);
_stateMachine.FireTrigger(sale, SaleEvent.AddItem, saleItem);
```
##State Machine Event Actions
What if you want to take the same action for a trigger across all of your states? You can define the trigger action on the state machine instead of a specific state. Here's the notification for cancelling a sale on the state machine.
```C#
_stateMachine
  .AddTriggerAction(SaleEvent.SaleCancelled, SendCancelNotification);
```

TODO: Trigger actions executed before transition conditions evaluated


Anytime vs single state