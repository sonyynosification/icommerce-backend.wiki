# Solutions overview
Since this is an MVP version, the design is simple. Customers are not required to login and they can actively look for products and even checkout the cart. Customers will interact with backend via a Frontend client.  
And for simplicity, currently the amount of products in stock are not taken into consideration. We assume that the operator will receive the orders after customers checked out, and will decide to confirm / cancel the order according to the current stock quantity.

## Search products
![image](https://user-images.githubusercontent.com/10216111/197002178-2814b7c9-e9db-4e64-90c9-9beb4dc8432d.png)
- Customers can search for products using some criterias: name (contains), color, brand, category (must use category ID), price (min and max) ...
- The request a response are subject to paging conditions. Default page is 0, and default size is 5.

## Add product to cart
![image](https://user-images.githubusercontent.com/10216111/197007293-20eec72c-1af3-4ac6-a9d4-40997336bfaf.png)

- After searching for their products, customer can add that product to their cart. Currently the API only supports adding one item to a cart, with specified quantity of items.
- When first added to cart, the Frontend client will have no cart information, so they will send a request with `cartId` = `null`.
- Backend will process and return the cart response, including generated `cartId` and its products, as well as the cost.
- The frontend client will store the `cartId` to its storage, and subsequent calls to add item to cart, will use this `cartId` in the request
- When adding an existing product in cart, the total amount will be the sum of existing amount in cart, with the newly added value. 

## Update products in cart
![image](https://user-images.githubusercontent.com/10216111/197008235-eca69eb3-f2c9-4068-8b0b-17b5bd32f605.png)

- When customers view their shopping cart, they can update number of items per product in cart, or remove an item from cart
- This API won't allow to add any new items, so any items that don't exist in cart will be disregarded.

## Checkout
![image](https://user-images.githubusercontent.com/10216111/197006966-a1bc81a0-defc-4d38-b9a9-1a4992b13cd0.png)
- Once customers decided to checkout the cart, they will click on `Checkout` button and provide their delivery information on the next screen.
- Currently only the `CASH` payment is supported but frontend will still provide that only option on screen for customer. And the checkout request is required to have `paymentMethod` to be `CASH`, it should not be empty.
- The server will update status of `cart` to be `PROCESSING`, and create an `order` with status `NEW`. Carts with `PROCESSING` status can not be updated.

# Database design
- The database in this project is created and managed using `Liquibase`. Sample data is created via a `CommandLineRunner` which would trigger on application startup, for profile `init-sample`.
- Currently the status and payment method are defined as Java Enum, but we will map it to the `code` property inside that enum, and store in the database.
- Brand and color can be considered to have separated tables, but for simplicity just keep them as string values.
The DB design is as below
![image](https://user-images.githubusercontent.com/10216111/196999400-3fe28923-1c5f-4539-94db-dad03c94bc4e.png)

