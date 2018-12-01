This is a college project for the Data representation & Querying module. It uses Angular 6 with Angular Material for styling of all elements. It also incorporates a MLab JSON database which is implemented using Mongo on the server.js file. Routing is also used throughout to swap between pages.

This application is a basic implementation of a video game shopping website. There are multiple pages which will be described below along with how to use them.

Regarding the design I have used a consistent minimal, clean and professional design throughout.

## Home Page
The home page is the base for the application, it's where all the products are displayed. 

![](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/blob/master/Wiki%20Images/Home1.JPG)

## Product Display
Each product is displayed in a grid. The number of columns in the grid depends on the size of the window and changes dynamically with the window. For each product you will see a platform image (specific to each platform), the title, platform, game image, description and the price.

### Delete Product
There is also a delete product button but it's only available to the Admin. **Please note, sometimes you need to go to another page and back to see the product deletion. As once running on the server the page reload function no longer worked so I had to remove it.**

### Add to cart
The user if logged in can also add a product to the cart, if they're not logged in it will display an error message like below. Adding to the cart works by getting the logged in user data which includes their current cart. It then adds the new product to a array of cart objects and then updates it the database using the same update function for re-usability.

![](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/blob/master/Wiki%20Images/Home5.JPG)

## Logged in
If logged in an icon and your username will display in the top right hand corner which also links to the profile page.

![](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/blob/master/Wiki%20Images/Home3.JPG)

## Menu
In the top left hand corner you will find the menu button which will slide out the menu with the options and elements listed below. Each of the pages are detailed further below.

* [Home Page](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/wiki) - Links back to the home page.
* [Add Product](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/wiki/Add-Product) - Allows the admin to add a purchasable product. (Only available if logged in as the admin)
* [Profile](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/wiki/Profile) - Displayed the logged in user details.
* [Login](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/wiki/Login) - Allows the user to login with their username and password.
* [Sign-Up](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/wiki/Sign-Up) - Allows the user to create a new account to login and purchase products.
* [Cart ](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/wiki/Cart)- Displays the users cart of items they have added.

![](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/blob/master/Wiki%20Images/Home4.JPG)

## Responsiveness
The page is also responsive if you drag the window in or out the grid of products will scale accordingly as shown below.

![](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/blob/master/Wiki%20Images/Home6.JPG)
![](https://github.com/MatthewSloyan/Data-Representation-Querying-Project/blob/master/Wiki%20Images/Home7.JPG)

## Features worth mentioning
* The fact only the admin is able to add/delete a product.
* Platform dependent images on every product.
* Clean consistent design
* The ability to add a product to a specific logged in users cart. (Uses a nested document on the database).
* Responsive grid layout so no matter the size of your window it displays right.

