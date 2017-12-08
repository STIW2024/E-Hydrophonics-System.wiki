# 1	USE CASE: MAKE REGISTER (EHS_01)

**1.1	 BRIEF DESCRIPTION**

This use case is initiated by the customer or seller. This use case will enable customer or seller to insert their personal information’s such as username, password, name, gender, email address, mobile number and home address in registration form in order to register and access into the system.

**1.2	 PRE-CONDITIONS**

Customer or Seller is not a member of the system.

**1.3	 CHARACTERISTIC OF ACTIVATION**

Event Driven (on customer’s or seller’s demand).

**1.4	 FLOW OF EVENTS**

**1.4.1	Basic Flow (EHS_01_01)**

•	This use case begins when customer or seller click ‘register button’ at Home Menu Screen.

•	The system shall display a new registration form on the screen.

•	Customer or Seller shall insert their personal information such as username, password, name, gender, email address, mobile number and home address in registration form. (A-1: Reset)

•	Customer or Seller shall click ‘submit button’ in order to confirm their registration process. (A-2: Cancel)

•	The system shall save customers or sellers inserted information into the system. (E-1: Invalid Info) (E-2: Incomplete Info)

•	The system shall send confirmation link to customer’s or seller’s email address that they registered.

•	Customer or Seller shall select and accept the confirmation link on their email site.

****1.4.2	Alternative Flow****
	 A-1: Reset. (EHS_01_02) 
•	Customer or Seller can click ‘reset button’ in order to clear information that inserted in registration form.
•	The system shall clear the informations that inserted by customer or seller in text fields.
	 
	 A-2: Cancel. (EHS_01_03)
•	Customer or Seller can click ‘cancel button’ in order to cancel the registration process.
•	The system shall cancel the registration process then display back Home Menu Screen.

1.4.3	Exceptional Flow
E-1: Invalid Info. (EHS_01_04)
The system shall display an error message “Invalid Info!” if customer or seller inserted invalid information in registration form.

E-2: Incomplete Info. (EHS_01_05) 
The system shall display an error message “Registration Info Incomplete!” if customer or seller failed to complete all the information that required in registration form.

1.5	 POST-CONDITIONS
	  Customer or Seller is a member of the system.

1.6	 RULE(S)
       	Not applicable.

1.7	 CONSTRAINT(S)
		Customer or Seller can register once only into the system.







2	USE CASE: LOGIN SYSTEM (EHS_02)

 







2.1	 BRIEF DESCRIPTION
This use case is initiated by the customer or seller or admin. This use case is enable customer or seller or admin to insert their username and password in order to login and access into the system.

2.2	 PRE-CONDITIONS
	Customer or Seller or Admin is not logged into the system.
	
2.3	 CHARACTERISTIC OF ACTIVATION
 Event Driven (on customer’s or seller’s demand or admin’s demand).

2.4	 FLOW OF EVENTS
2.4.1	Basic Flow (EHS_02_01)
•	Customer or Seller or Admin shall click ‘login button’ at Home Menu Screen.
•	The system shall display Login Menu Screen.
•	Customer or Seller or Admin shall insert their username and password then click at ‘login button’. (A-1: Forget Username or Password) (A-2: Reset)
•	The system shall authenticate the authorised customer or seller or Admin with the inserted username and password. (E-1: Invalid Username or Password)
•	The system shall display welcome message “Welcome to E-Hydroponics System!”
•	The system shall display Main Menu Screen.



2.4.2	Alternative Flow
	  A-1: Forget Username or Password. (EHS_02_02)
•	Customer or Seller can click ‘forget username or password button’ at Login Menu Screen if customer or seller forget their username or current password that used to login into the system.
•	The system shall display Reset Password Screen.
•	Customer or Seller shall insert email address that they registered in the system then click ‘confirm button’. 
•	The system shall verify authorised email address then send a new password to customer’s or seller’s email site.
•	The system shall refresh then display back to Login Menu Screen.

	  A-2: Reset. (EHS_02_03)
•	Customer or Seller or Admin can click ‘reset button’ if they inserted username or password incorrectly at Login Menu Screen.
•	The system shall clear information that inserted by customer or seller or Admin in text fields at Login Menu Screen.
2.4.3	Exceptional Flow
E-1: Invalid Username or Password. (EHS_02_04) 
The system shall display an error message “Invalid Username or Password!” if customer or seller or Admin inserted either their username or password incorrectly at Login Menu Screen.
	
2.5	 POST-CONDITIONS
	 Customer or Seller or Admin is logged into the system.

2.6	 RULE(S)
       	Customer or Seller shall register first before login and access into the 			system.

2.7	 CONSTRAINT(S)
		The system shall immediately block the customer’s or seller’s account if  			they inserted their password three times incorrectly during login into the 		system.
	




3	USE CASE: MANAGE PERSONAL INFO (EHS_03)

 







3.1	 BRIEF DESCRIPTION
This use case is enable customer or seller to manage their personal information such as username, password, name, gender, email address, mobile number and home address.

3.2	 PRE-CONDITIONS
	Customer or Seller must logged into the system.
	
3.3	 CHARACTERISTIC OF ACTIVATION
 Event Driven (on customer’s or seller’s demand).

3.4	 FLOW OF EVENTS
3.4.1	Basic Flow (EHS_03_01)
•	Customer or Seller shall click at ‘manage info button’ on the Main Menu Screen.
•	The system shall display Personal Info Screen.
•	Customer or Seller can update their username, name, gender, email address, mobile number and home address by inserting their latest information at each text fields. (A-1: Change Password) (A-2: Reset) 
(A-3: Cancel)
•	Customer or Seller shall click ‘save button’ in order to save their latest personal information into the system.
•	The system shall save customer’s or seller’s latest information into the system. (E-1: Incomplete Info)
•	The system shall refresh then display back to Main Menu Screen.


3.4.2	Alternative Flow		
	  A-1: Change Password. (EHS_03_02)
•	Customer or Seller can change current password by click ‘change password button’ at Personal Info Screen.
•	The system shall display Change Password Screen. 
•	Customer or Seller shall insert their current password and new password then click ‘confirm button’ in order save their new password into system. 
•	The system shall save customer’s or seller’s new password into the system then display a message “Password Changed!” (E-2: Incorrect Password)
•	The system shall refresh then display back Main Menu Screen.	  
	  A-2: Reset. (EHS_03_03)
•	Customer or Seller can click ‘reset button’ to clear the information that inserted on the screen.
•	The system shall clear all information that inserted in text fields.

	  A-3: Cancel. (EHS_03_04)
•	Customer or Seller can click ‘cancel button’ at Personal Info Screen in order to cancel the updates process.
•	The system shall cancel the update process then display back to Main Menu Screen.

3.4.3	Exceptional Flow
E-1: Incomplete Info. (EHS_03_05)
The system shall display an error message “Info Incomplete!” if customer or seller failed to complete all the information that required during updating process.

E-2: Incorrect Password. (EHS_03_06) 
The system shall verify then display an error message “Incorrect Password. Please try again!” if customer or seller have inserted their current password incorrectly during change password process.
	
3.5	 POST-CONDITIONS
	 Not Applicable.

3.6	 RULE(S)
       	Not Applicable.
3.7	 CONSTRAINT(S)
		The system shall logout customer or seller from the system if they inserted 		their current password incorrectly for three times continuously.









































4	USE CASE: VIEW CATALOGUE (EHS_04)







4.1	 BRIEF DESCRIPTION
This use case is enable customer to view catalogue that consists of all hydroponic items in the system.

4.2	 PRE-CONDITIONS
	Customer must logged into the system.
	
4.3	 CHARACTERISTIC OF ACTIVATION
 Event Driven (on customer’s demand).

4.4	 FLOW OF EVENTS
4.4.1	Basic Flow (EHS_04_01)
•	Customer shall click at ‘view catalogue button’ on Main Menu Screen.
•	The system shall display categories of Hydroponics items on Product Menu Screen.
•	Customer shall click on any category in order to views all items for selected category.
•	The system shall display all items for selected category. 
•	Customer shall click on item in order to view its full descriptions such as item’s code, name, price, functions, picture and number of stock that available in the system.
•	The system shall display item’s full description on Product Menu Screen. 
4.4.2	Alternative Flow		
	  No Alternative Flow.

4.4.3	Exceptional Flow
  	  No Exceptional Flow.	
4.5	 POST-CONDITIONS
	 Not Applicable.

4.6	 RULE(S)
       	Not Applicable.

4.7	 CONSTRAINT(S)
	Not Applicable.	


































5	USE CASE: MAKE ORDER (EHS_05)


5.1	 BRIEF DESCRIPTION
	This use case is enable customer to make orders from category of hydroponic 	items in the system.

5.2	 PRE-CONDITIONS
	Customer must logged into the system. 

5.3	 CHARACTERISTIC OF ACTIVATION
 Event Driven (on customer’s demand).

5.4	 FLOW OF EVENTS
5.4.1	Basic Flow (EHS_05_01)
•	Customer shall click ‘add to cart button’ on Product Menu Screen in order to add orders into My Shopping Cart.
•	The system shall add customer’s orders into My Shopping Cart. 
(A-1: Make Purchase) (A-2: Delete Order) (A-3: Update Order) 
(A-4: View Order List) (A-5: Cancel Order) (E-1: No Stock)
5.4.2	Alternative Flow		
  A-1: Make Purchase. (EHS_05_02)
•	Customer can click ‘purchase button’ on My Shopping Cart in order to purchase items from the system. 
•	The system shall display Payment Screen that consists of payment details such as total amount and payment mode.
•	Customer can select payment mode then click ‘confirm button’ to proceed purchase process. (A-1.1: Online Banking) (A-1.2: Credit Card) (A-1.3: Debit Card) (A-6: Reset) (A-7: Cancel) (E-2: Payment Mode is Not Selected)
•	The system shall proceed payment process based on customer’s payment mode selection.
•	The system shall display payment receipt after customer made payment.
•	Customer shall click ‘ok button’ to close the payment receipt.
•	The system shall close the payment receipt then display back to Main Menu Screen.

  A-1.1: Online Banking. 
•	Customer can select online banking as payment mode on Payment Screen.
•	The system shall display bank accounts such as RHB and Bank Islam.
•	Customer can select bank account then click ‘continue button’ in order system connect link with bank page.
•	The system shall display Bank Screen.
•	Customer shall insert username and password then click ‘login button’ in order to login into bank account system. (A-6: Reset) (A-7: Cancel)
•	The system shall verify authorised customer with inserted username and password then display TAC Screen. (E-3: Invalid Username or Password)
•	Customer shall insert TAC number then click ‘confirm button’ to complete payment process. (A-6: Reset)
•	The system shall verify TAC number then complete the payment process. 
   
  A-1.2: Credit Card. 
•	Customer can select credit card as payment mode on Payment Screen.
•	The system shall display Card Account Screen.
•	Customer shall insert card number then click ‘confirm button’ to complete payment process. (A-6: Reset) (A-7: Cancel)
•	The system shall verify card no then complete the payment process.  
   
  A-1.3: Debit Card.   
•	Customer can select debit card as payment mode on Payment Screen.
•	The system shall display Debit Account Screen.
•	Customer shall insert bank account number then click ‘confirm button’ to complete payment process. (A-6: Reset) (A-7: Cancel)
•	The system shall verify account number then complete the payment process.

  A-2: Delete Order. (EHS_05_03)
•	Customer can click ‘delete button’ in order to delete orders from My Shopping Cart.
•	The system shall delete customer’s order from My Shopping Cart.

A-3: Update Order. (EHS_05_04)
•	Customer can click ‘add button’ in order to add more item’s order into My Shopping Cart.
•	The system shall add customer’s update orders into My Shopping Cart.

	 A-4: View Order List. (EHS_05_05)
•	Customer can click ‘view order button’ to view all orders in My Shopping Cart.
•	The system shall display list of customer orders in My Shopping Cart. 

	A-5: Cancel Order. (EHS_05_06)
•	Customer can click ‘cancel button’ to cancel orders in My Shopping Cart.
•	The system shall cancel customer orders then display back to Product Menu Screen.

	 A-6: Reset. (EHS_05_07)
•	Customer can click ‘reset button’ in order to clear the information that inserted or radio button selection.
•	The system shall clear the information that inserted by customer in each text fields or radio button selection.

	 A-7: Cancel. (EHS_05_08)
•	Customer can click ‘cancel button’ if customer want to cancel the purchase or payment process.
•	The system shall cancel the purchase or payment process then display back to Product Menu Screen.
5.4.3	Exceptional Flow
E-1: No Stock. (EHS_05_09)
The system shall display an error message “No Stock!” if items not available in the system.
 
E-2: Payment Mode is Not Selected. (EHS_05_10)
The system shall display an error message “Payment Mode is Not Selected!” if customer not select the radio button of payment mode.	

E-3: Invalid Username or Password. (EHS_05_11)
The system shall display an error message “Invalid Username or Password!” if customer inserted username or password incorrectly.


5.5	 POST-CONDITIONS
	 Customer have purchase orders from system.
5.6	 RULE(S)
       	Customer shall select the payment mode before proceed to next payment 		process.

5.7	 CONSTRAINT(S)
		Not Applicable.


































6	USE CASE: MANAGE ITEM (EHS_06)

 







6.1	 BRIEF DESCRIPTION
This use case is enable seller to manage item in the system.

6.2	 PRE-CONDITIONS
	Seller must logged into the system.	

6.3	 CHARACTERISTIC OF ACTIVATION
 Event Driven (on seller’s demand).

6.4	 FLOW OF EVENTS
6.4.1	Basic Flow (EHS_06_01)
•	Seller shall click ‘manage item button’ at Main Menu Screen.
•	The system shall display the Manage Item Screen.
•	Seller shall add new item entry’s descriptions such as item’s code, name, price, functions, picture and quantity into item list of the system. 
(A-1: Delete Item) (A-2: Update Item) (A-3: Reset) (A-4: Search Item) 
(E-3: Item is Already Exist)
•	The system shall add and save new item entry and its descriptions into the system. (E-1: Incomplete Info)
•	Seller shall click ’home button’ in order to go back to Main Menu Screen.
•	The system shall display back to Main Menu Screen.
6.4.2	Alternative Flow		
	  A-1: Delete Item. (EHS_06_02)
•	Seller can click ‘delete button’ in order to delete item from item list.
•	The system shall delete that item from item list. 
	


	  A-2: Update Item. (EHS_06_03)
•	Seller can click ‘update button’ in order to update item’s descriptions such as name, price, functions, picture and its quantity.
•	The system shall save item’s updates information into item list of the system. 

	  A-3: Reset. (EHS_06_04)
•	Seller can click ‘reset button’ to clear all the item’s information that inserted on the screen.
•	The system shall clear all item’s information that inserted by seller.

	  A-4: Search Item. (EHS_06_05)
•	Seller can insert item’s id then click ‘search button’ to search and retrieves item’s information from item list.
•	The system shall search for the item from item list of system based on item’s id that inserted by seller. (E-2: Item is Not Found)
•	The system shall display that item’s full descriptions for seller view.

6.4.3	Exceptional Flow
E-1: Incomplete Info. (EHS_06_06)
The system shall display an error message “Incomplete Info!” if seller not complete all the details that required during updating item’s information.

E-2: Item is Not Found. (EHS_06_07)
The system shall display an error message “Item Not Found!” if item that search by seller is not available in the item list of the system. 

E-3: Item is Already Exist. (EHS_06_08)
The system shall display an error message “Item Already Exist!” if seller add item twice with same item’s code into item list of the system.
	
6.5	 POST-CONDITIONS
	 Not Applicable.

6.6	 RULE(S)
    		Seller can only updates the item’s information after adding item in item list 		of the system.

6.7	 CONSTRAINT(S)
		Not Applicable.
7	USE CASE: MANAGE CUSTOMER & SELLER (EHS_07)

 







7.1	 BRIEF DESCRIPTION
This use case is enable admin to manage customer and seller in the system.

7.2	 PRE-CONDITIONS
	Admin must logged into the system.	

7.3	 CHARACTERISTIC OF ACTIVATION
 Event Driven (on admin’s demand).

7.4	 FLOW OF EVENTS
7.4.1	Basic Flow (EHS_07_01)
•	Admin shall click ‘manage customer and seller’ button at main menu of the their screen
•	The system shall display the Manage Item Screen.
•	Admin shall add new seller into the system. (A-1: Delete Seller) (A-2: Update Seller) (A-3:reset) 
•	Admin shall manage customer details. (E-1: Incomplete Details)
•	Admin shall click ’home button’ in order to go back to Main Menu Screen.
•	The system shall display back to Main Menu Screen.
7.4.2	Alternative Flow		
	  A-1: Delete Seller. (EHS_07_02)
•	Admin can click ‘delete button’ in order to delete a seller form the list of seller.
•	The system shall delete that seller from seller list. 
	


	  A-2: Update Item. (EHS_07_03)
•	Admin can click ‘update button’ in order to update seller details such as name, personal information and etc.
•	The system shall save sellers updates information into the system. 

	  A-3: Reset. (EHS_07_04)
•	Admin can click ‘reset button’ to clear all the sellers’ information that inserted on the screen.
•	The system shall clear all sellers information that inserted by admin.

7.4.3	Exceptional Flow
E-1: Incomplete Details. (EHS_07_05)
The system shall display an error message “Incomplete details!” if customer not complete all the details that required during make purchase to Admin page.

7.5	 POST-CONDITIONS
	 Not Applicable.

7.6	 RULE(S)
    		Not Applicable.

7.7	 CONSTRAINT(S)
		Not Applicable.
