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
<img width="912" height="576" alt="LoginPage" src="https://github.com/user-attachments/assets/68f1bb51-9b21-44c1-a64a-f1bd2590a3e1" />
