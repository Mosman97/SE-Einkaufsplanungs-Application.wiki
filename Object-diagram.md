@TODO: extend object diagram after class diagram is finished
@startuml

left to right direction

title SE Project - Object diagram (Backend)

object WeihenstephanMilch
object WeizenBrot
object WeihenstephanButter
object Kurzeinkauf
object Pathfinding1
object MainActivity1

WeihenstephanMilch --o Kurzeinkauf : contains
WeizenBrot --o Kurzeinkauf : contains
WeihenstephanButter --o Kurzeinkauf : contains
Pathfinding1 o-- Kurzeinkauf : has
MainActivity1 o-- Kurzeinkauf : handles
MainActivity1 -- Pathfinding1 : calls

WeihenstephanMilch : name = Weihenstphan
WeihenstephanMilch : category = Milch
WeihenstephanMilch : pos_x = 5
WeihenstephanMilch : pos_y = 6

WeihenstephanButter : name = Weihenstphan
WeihenstephanButter : category = Butter
WeihenstephanButter : pos_x = 5
WeihenstephanButter : pos_y = 5

WeizenBrot : name = Weizen
WeizenBrot : category = Brot
WeizenBrot : pos_x = 16
WeizenBrot : pos_y = 12

Kurzeinkauf : name = Kurzeinkauf
Kurzeinkauf : layout = Bitmap1
Kurzeinkauf : Products (start) = Weizenbrot

Pathfinding1 : shoppinglist = Kurzeinkauf
Pathfinding1 : entrance = (50,0)
Pathfinding1 : exit = (2000,0)

MainActivity1 : shoppinglist = Kurzeinkauf

@enduml

![](https://imgur.com/a/RkqpIxB.png)