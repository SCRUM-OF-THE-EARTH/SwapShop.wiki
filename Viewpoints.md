# Logical View
## Class Description

### Communicator
The communicator class is used to handle any API in the app.
it uses a file called `APICommands.js` in the `helpers` directory 

`APICommands` is an array of json items that are used to create API urls
each json item contains three values:
  -  command : the chosen name of a API command set by the developer
  - file : the name of API file the user wants the command to call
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
 - `deleteAccount()` function : which takes in no parameters and will delete the user account from the database. It will return the results of the response from the api call

the `Registering_User` is a sub class of User_account responsible for creating and 
posting new user accounts

it has the following methods:
 - `register_Account()` which takes in (string password) and returns true if the registration was a success and false if something went wrong

### Trade_Item
Trade item is used to create and store items fetched from the database of trading items
 it has 10 parameters:
   `item_name` - the name of the item (string)
   `item_value` - the estimated value of the item (float)
   `owner` - the user account that posted the item (User_Account)
   `item_description` - the description provided to the trade item (string)
   `id` - the id of the trade item (integer)
   `images` - a list of images that belong to the item
   `date_created` - the date the item was created and posted
   `exchange` - a list of tags for classification of items wanted in exchange
   `sold` - the sold status of the item: 0 for available and 1 for sold
   `tags` - a list of tags that classify the posted image

it has the following methods:
 - the get and set methods for each parameters
 - `createItemBlock()` is used to generate the react GUI elements that make up the trade item components on the home screen
 - `compareTerm()` which is used to compare the item's name to some search term it takes in a string and returns true if the item contains the the search term
 - `upateSoldStatus()` which is used to update the sold status of the item from 1 to 0 or vice versa
 - `getImageSlidShow()` which is used to prepare a list of json items to be displayed in the slideshow of the items images
 - `compareTerm()` which is used to compare the name of the item to a search term. returning true if the the name includes the search term and false otherwise
 - `addTag()` which adds a tag to the list of classifying tags
 - `addExchangeTag()` which adds a tag to the list of offer interests for the item
 - and various get and set methods for each attribute of the class 

### Item_list
the item list class is used as a data structure to contain and manage:
 - all the posted trade item from users
 - the list of users who have accounts in the swapshop
 - the list of chats that exist between a users
 - etc.

It has 6 attribtes:
 - `command` - the command used to call and API to fetch the list of items in the item list from the database (string)
 - `json_items` - the list of items in json form (json string)
 - `items` - the list of items once loaded into respective classes (list)
 - `filteredResults` - the list of items after search, sort and filters have been applied (list)
 - `searchTerm` - the current acting search term on the item list (string)
 - `communicator` - the communicator used to make calls to the database

it has the following methods:
 - get and set methods for each parameters
 - `fetchItems()` which is used to get the json_array from the communicator it takes in a command name (command) which it passes on to the communicator it sets the json_item to the results of the communicators request
 - `loadItems()` which is used to translate the items in the json_array into a list of objects in the desired type it takes in a constructor function which is a callback function used to create an new instance of the object the developer desires it will go through each json object and create an Object for it and push it to the items array
 - `addItem()` which is used to create a new object using the call back constructor function and both add it to the json items and items array as well as make an api call to insert into a database
 - `deleteItem()` which is used to an item from the database by ID. It also makes a call to `removeItemByID()` which removes the item from the item list's items. It will return true if successful 
 - `searchItems()` which will filter the items in the list by a search Term and update the current `searchTerm`
 - `findByID()` which will search through the list of items and find an item with the matching id. it will return false if no item is found.
 - `removeItemByID()` which will search through the list's items and remove the item from the `item` list and `json_item` list the with the corresponding id. if no matching id is found then the method does nothing.
 - various get and set method for the class attributes

The `Trade_item_list` is a sub class of `Item_list`. It is used to store and manage specifically a list a trade items.

it has 3 attributes:
 - `index` - the index of the sorting chosen by the user (int)
 - `Activetags` - a list of selected tags currently filtering the item list (list [Tag])
 - `login_user` - the active user current navigating the app (User_Account -> Login_User)

it as the following methods:
 - `Sort()` which sorts the list of items according to an index. It also updates `index`.
 - `searchItems()` which overrides the parent `searchItems()` and updates `searchTerm`. It filters the list of trade items according to this `searchTerm`
 - `filterByTags()` which updates the list of tags filtering the items. It filters the list of trade items by this list of tags and returns the `filteredResults`.
 - `filterByOwner()` which filters the list of items by and id associated with a user account. It will return these `filteredResults`

The `Tag_list` is a sub class of `Item_List` used to store and manage a list of tags

it has the following methods:
 - `getTags()` which is used to prepare the list of tags into a list of json objects that can be loaded into a drop down menu
 - `addTag()` which is used to add a Tag to the list of items in the `Tag_list`

### Tag

The `Tag` class is used to create a tag object which can classify the type and category of a trade item in the app

it has 4 attributes:
 - `name` - the name of the tag (string)
 - `date_created` - the date the tag was created (string)
 - `id` - the id of the tag (int)
 - `exchange` -  a flag to signal if the tag is being used as a descriptive tag or an exchange interest tag

it has the following methods:
 - `getTagValue()` which gets the details of the tag in json form to be used in a drop down box
 - `compareTerm()` which compares the name of the tag to a search term. it returns true if the tag name contains the search term and false otherwise

 
## Class Diagram
![Class diagram for swap shop](https://github.com/SCRUM-OF-THE-EARTH/SwapShop/blob/main/wiki_images/SwapShop%20Class%20Diagram_v4.png)

## State Diagram
![State diagram for swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20State%20Diagram.png)

# Development View

## Component Diagram
 The app has 4 components:
 - The `user` component which requires the Authentication interface and the Login/Sign up interface.
 - The `Database` component, responsible for storing and executing the API's for the app and the storage of file for the app needed across users such as profile and trade images. which provides the authentication and Storage interfaces.
 - The `client device` which is the main platform for the app. It organises and displays the trade items, user accounts, tags and chats for the app. Whcih requires the Login and Browse interface.
 - The `Feed` component which is responsible for displaying the items from the database to the user on the app. Which provides the Browse interface and requires the storage interface.

![Component diagram for swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/Component%20Diagram%201.png)

# Process View

## Activity Diagram

![Activity diagram from swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20Activity%20Diagram.png)


## Sequence diagram
![Sequence diagram for swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20Sequence%20Diagram.png)

# Physical View
## Deployment Description

## Deployment diagram
![Deployment diagram for swapShop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20Deployment%20Diagram.jpeg)

# Scenarios

![Use case diagram for swapshop](https://raw.githubusercontent.com/SCRUM-OF-THE-EARTH/SwapShop/main/wiki_images/SwapShop%20UseCase%20Diagram.png)