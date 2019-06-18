# Use Case Diagram
 
## 1. Use Case
1. Name of use case: Create list
2. Nr. : 1
3. Objective: The User creates a new list with all the items he wants to buy
4. Scope: global
5. Level: main functionality
6. Categorie: primary
7. Involved Classes: Shoppinglist, Product, Supermarket
8. Precondition: User has to have selected the right interface
9. Postcondition (success): List is saved
10. Postcondition (failure): User is returned to main menu. An error message is displayed. 
11. Actors: User
12. Trigger: "New List"-Button clicked
13. Actions to exectue:
    1. Choose supermarket
    2. Enter product categorie
    3. Choose product (brand)
    4. Add product to list
    5. IF not finished: GOTO Step 2
    6. Save list
14. Extensions: -
15. Actions in case of exeption: 
    ????

## 2. Use Case
1. Name of use case: Delete list
2. Nr. : 2
3. Objective: The list the user had selected is deleted.
4. Scope: global
5. Level: secondary functionality
6. Categorie: optional
7. Involved Classes: Shoppinglist
8. Precondition: The user has selected a shoppinglist.
9. Postcondition (success): The selected shoppinglist is deleted
10. Postcondition (failure): The user is informed about an error
11. Actors: user
12. Trigger: "Delet"-Button in list interface is clicked
13. Actions to exectue:
    1. The selected list gets deleted
    2. The user is returned to the main menu
14. Extensions: A security check can be implemented 
15. Actions in case of exeption: 

## 3. Use Case
1. Name of use case: Add item to list
2. Nr. : 3
3. Objective: The User can edit add products to the current shoppinglist
4. Scope: global
5. Level: main functionality
6. Categorie: primary
7. Involved Classes: Shoppinglist, Product
8. Precondition: The user has selected a shoppinglist.
9. Postcondition (success): An item is added to the list
10. Postcondition (failure): The list is unchanged
11. Actors: user
12. Trigger: Item "Add"- or "Delet"-Button is pressed
13. Actions to exectue:
    1. The User types product category of the product he wants to add
    2. A List is shown with all products from that category
    3. The user selects one of the Products
    4. The Product is added to the current shoppinglist
    5. The user is returned to the shoppinglist view
14. Extensions: A suggestion is shown when the user types the product category
15. Actions in case of exeption: 

## 4. Use Case
1. Name of use case: Load list
2. Nr. : 4
3. Objective: The User can load one of his former lists
4. Scope: global
5. Level: secondary functionality
6. Categorie: optional
7. Involved Classes: Shoppinglist
8. Precondition: The user has selected the "load list" view in the main menu.
9. Postcondition (success): The selected shoppinglist is loaded and displayed (selected)
10. Postcondition (failure): The user is informed about an error and returned to the main menu
11. Actors: user
12. Trigger: "Load List"-Button clicked
13. Actions to exectue:
    1. A list of all saved shoppinglists is displayed
    2. The user clicks one of the lists
    3. The list is loaded and displayed
14. Extensions: -
15. Actions in case of exeption: 

## 5. Use Case
1. Name of use case: Start nagivation
2. Nr. : 5
3. Objective: The user can see the optimal path through the supermarkt he wants to shop in.
4. Scope: global
5. Level: main functionality
6. Categorie: primary
7. Involved Classes: Shoppinglist, NavigatonController, Position?, Supermarket
8. Precondition: The user has selected a shoppinglist.
9. Postcondition (success): The Users is shown a map with a highligthed route.
10. Postcondition (failure): The user is informed about an error and returned to the shoppniglist screen
11. Actors: user
12. Trigger: "Start Navigation"-Button in list interface is clicked
13. Actions to exectue:
    1. The route is calculated
    2. A map is with the route is shown
14. Extensions: 
    The map show the position of the user.
    The map could have a feature to check items that were already bought. 
15. Actions in case of exeption: 

## 6. Use Case
1. Name of use case: Remove item from list
2. Nr. : 6
3. Objective: The User can remove products from the list
4. Scope: global
5. Level: main functionality
6. Categorie: secondary
7. Involved Classes: Shoppinglist, Product
8. Precondition: The user has selected a shoppinglist.
9. Postcondition (success): The product is removed from the list
10. Postcondition (failure): The list is unchnaged
11. Actors: user
12. Trigger: The "Delete"-Button of an item is pressed
13. Actions to exectue:
    1. The selected item is removed from the current list
14. Extensions: 
    Change trigger to slide item in list 
15. Actions in case of exeption: 

## UML (PlantUML)
![](https://i.imgur.com/NObNTzM.png)


@startuml

title SE-Project - Use Case Diagram

left to right direction

:User:

rectangle Shoppingapp { 
usecase (Start navigation) as sn 
rectangle List_administration {
usecase (Create list) as cl 
usecase (Add item to list) as el 
usecase (Remove item from list) as rl
usecase (Delete list) as dl 
usecase (Load list) as ll 
} 
}

sn -- User 
cl -- User 
ll -- User 
el -- User 
dl -- User
rl -- User

@enduml