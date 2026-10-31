Pomegranate Mobile App

The Pomegranate Mobile App is intended to help manage Orders for those who mostly use email for those orders.

Overview of the Pomegranate Mobile App:
```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Login
    Login --> Orders
    Loading --> Orders
    Orders --> Order
    Orders --> NewOrder
    Orders --> Messages
    Order --> AddItem
    Order --> ViewMessage 
    Messages --> Orders
    Messages --> Message
```

## Loading Page

Typical loading page.  Should display a spinning pomegranate.


## Login Page

Typical login page.  User provides login information that was setup by their administrator and then they can get to work.
Login is stored so users only need to login once per day.

<img width="912" height="576" alt="LoginPage" src="https://github.com/user-attachments/assets/68f1bb51-9b21-44c1-a64a-f1bd2590a3e1" />


## Orders Page

This is where users can manage Orders (review existing Orders or create new ones).

<img width="913" height="612" alt="OrdersPage" src="https://github.com/user-attachments/assets/fcd8bc3f-d3a3-47b5-9311-fbf663324d16" />


## New Order Page

Where a User creates a new Order.

<img width="912" height="576" alt="NewOrderPage" src="https://github.com/user-attachments/assets/a9eb4142-452f-4740-a7ec-dd9aaaf392ab" />

The "Supplier" field is a drop-down of Suppliers that the Order can be sent to.  Select one from the list.

The "Order # Prefix" field is an entry field that will be filled in with the default for the Supplier, once the Supplier is chosen.  The user can enter a different value if they need to.

The "Save" button saves the current information about the Order and returns the user to the "Orders Page".

The "Send" button saves the current information about the Order, sends the Order to the Supplier and returns the user to the "Orders Page".

The "Cancel" button returns the user to the "Orders Page" without saving any information about the Order.

### Add Item Popup and Delete Item Popup (Popups from the New Order Page)

<img width="912" height="672" alt="OrderPagePopups" src="https://github.com/user-attachments/assets/b5b9f32b-119a-4220-b293-6faf514c4491" />


## Order Page

<img width="912" height="576" alt="EditOrderPage" src="https://github.com/user-attachments/assets/717d3910-7702-4a30-9eab-9ad203ba18b6" />


## View Message Popup

<img width="912" height="516" alt="ViewMessagePopup" src="https://github.com/user-attachments/assets/2b632237-9b95-49bd-98cc-2e2b4364b4de" />


## Messages Page

<img width="912" height="576" alt="MessagesPage" src="https://github.com/user-attachments/assets/40cbfaef-5ca1-484e-88a9-cb1d446e0df7" />


## Message Page

<img width="912" height="576" alt="MessagePage" src="https://github.com/user-attachments/assets/0906fd3c-bcaf-4c9c-bf83-d5656aa3521e" />


## New Message Popup

<img width="912" height="516" alt="NewMessagePopup" src="https://github.com/user-attachments/assets/864bab75-f895-4a93-b862-4b84862ff59d" />

