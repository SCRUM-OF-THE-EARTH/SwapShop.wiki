# Logical View
## Class Description

### Communicator
The communicatr class is used to handle any API in the app.
it uses a file called `APICommands.js` in teh `helpers` directory 

`APICommands` is an array of json items that are used to create API urls
each json item contains three values:
  -  command : the chosen name of a API command set by the developer
  - file : the name of API file the user want sthe command to call
  - param_names : an array of strings that represent the keys for the parameters passed to the API for  the `$_REQUEST['key']`
  
When we want to communicator to execute one of these commands:
The communicator has a method called `makeRequestByCommand` which takes in 2 parameters:
  - commandName - the name of the command we want to execute
  - param_values - an array of values for the respective parameter_names in the commands jsonObject
  
 The communicator then checks whether the API call was successful and returns:
  - the results of the API call in a json format if the call succeeded
  - false if the API call failed

### User_Account

the `User_Account` class is used to store and manage and account of a user based on the details from 
the database
it has 5 parameters
   `fname` - the first name of the user (string)
   `lname` - the last name of the user (string)
   `username` - the chosen username of the user (string)
   `email` - the email address of the user (string)
   `id` - the id of the user account (integer)

it has the following methods:
 - the get and set methods for each parameter

the `Login_user` is a sub class of `User_Account` that is used to validate a user's input in order to try and
log them into an existing account

it has the following methods:
 - `Login()` function which : takes in (string password) which returns true if the login attempt was successful and false if something went wrong

the Register User is a sub class of User_account responsible for creating and 
posting new user accounts

it has the following methods:
 - `register_Account()` which takes in (string password) and returns true if the registration was a success and false if something went wrong

### Trade_Item
Trade item is used to create and store items fetched from the database of trading items
 it has 5 parameters:
   `item_name` - the name of the item (string)
   `item_value` - the estimated value of the item (float)
   `owner` - the user account that posted the item (User_Account)
   `item_description` - the desiption provided to the trade item (string)
   `id` - the id of the trade item (integer)

it has the following methods:
 - the get and set methods for each parameters
 - `createItemBlock()` is used to generate the react GUI elements that make up the trade item components on the home screen
 - `compareTerm()` which is used to comapre the item's name to some searchTerm it takes in a string and returns true if the item contains the the search term

### Item_list
the item list class is used a data structure to contain and manage:
 - all the posted trade item from users
 - the list of users who have accounts in the swapshop
 - the list of chats that exist between a userst
 - etc.

it has the following methods:
 - get and set metods for each parameters
 - `fetchItems()` which is used to get the json_array from the communicator it takes in a command name (command) which it passes on to the communicator it sets the json_item to the results of the communicators request
 - `loadItems()` which is used to translate the items in the json_array into a list of objects in the desired type it takes in a constructor function which is a callback fucntion used to create an new instance of the object the developer desires it will go through each json object and create an Object for it and push it to the items array
 - `addItem()` which is used to create a new object usign the call back constructor function and both add it to the json items and items array as well as make an api call to insert into a database


## Class Diagram
![Class diagram for swap shop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20Class%20Diagram%20-%20Page%201.png)





## State Description

## State Diagram
![State diagram for swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20State%20Diagram.png)

# Development View

## Component Description

## Component Diagram

![Component diagram for swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/Component%20Diagram%201.png)

#Process View

## Activity description

## Activity Diagram

![Activity diagram fro swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20Activity%20Diagram.png)


## Sequence diagram
![Sequence diagram for swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20Activity%20Diagram.png)

# Physical View
## Deployment Description

## Deployment diagram
![Deployment diagram for swapShop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20Deployment%20Diagram.jpeg)

# Scenarios

![Use case diagram for swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20UseCase%20Diagram.png)