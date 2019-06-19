
@startuml

title SE-Projekt - Class Diagram (Backend)
class Shoppinglist
{
layout: Bitmap
listofProducts: List<Product>
addProduct(Product newProduct)
deleteProduct(Product oldProduct)
}

class Product
{
name: string
categorie: string
position_x: int
position_y: int
}

class Pathfinding
{
entrace: Position
exit: Position
returnBitmap(): Bitmap
}

class MainActivity
{
startNavigation(Shoppinglist)
}

Pathfinding "1" o-- "1" Shoppinglist : has
Pathfinding "1" --o "1" MainActivity : calls
Product "n" --o "m" Shoppinglist : contains
MainActivity "1" o-- "1" Shoppinglist : handels

@enduml


![](https://i.imgur.com/TAdvKgy.png)