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
5. Level: secondary function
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
1. Name of use case: Edit list

## 4. Use Case
1. Name of use case: Load list

## 5. Use Case
1. Name of use case: Start nagivation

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
        usecase (Edit list) as el 
        usecase (Delete list) as dl 
        usecase (Load list) as ll 
    }
}

sn -- User 
cl -- User 
ll -- User 
el -- User 
dl -- User 

@enduml