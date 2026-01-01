# PyPOS
A simple and easy to use POS System for small events and venues. 

The system consists of a few Websites, the default user after Starting it is an Admin and the password will be admin123. 
After loging in you can change the Password and add more users.
There are 2 types of users, admins and waiters, admins can access the admin menu with all it's features like setting up reciept printers(needs to be a network ESCPOS Printer) changing the items, itemprices and categories, add and remove users what so ever. 
Waiters can only access the POS Screen. 

There is the option to add and remove customers, add money to there accounts and bill their account, balance can not become negative and can easily be topped up by using the cusomers dashboard, at the Moment the customers dashboard does not require a login and is not linked anywhere. So you have to manually go to http://your-ip:8020/kunden to access that screen. 
Billing a Customer is done by adding the name or number assiged to the text input field before pressing the pay button. 
If the POS has a valid SSL Certificate or if you use chrome on an Android phone and add the servers ip to chrome://flags "Insecure origins treated as secure" a new button will be available to use the phones NFC Scanner, by that you can scan an NFC tag an use it's UDID for payment. 

There a further options to use a KDS Kitchen Display System and a Pickup screen also via Webviews, meant to be displayed in a kiosk browser, you can cycle the state of the order on the KDS by touching it, as soon as it reaches state 2 "Finish" the Pickup Number is displayed on the pickup screen. 
