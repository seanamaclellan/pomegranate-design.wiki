Overview of the Pomegranate Mobile App:

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Login
    Login --> Orders
    Orders --> Order
    Orders --> NewOrder
    Orders --> Messages
    Order --> AddItem
    Order --> ViewMessage 
    Messages --> Orders
    Messages --> Message
```
