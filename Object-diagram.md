@TODO: extend object diagram after class diagram is finished
@startuml

title Simple Object Diagram

object WeihenstephanMilch
object WeizenBrot
object WeihenstephanButter
object Shoppinglist1
object NavigtionController1

WeihenstephanMilch --o Shoppinglist1 : contains
WeizenBrot --o Shoppinglist1 : contains
WeihenstephanButter --o Shoppinglist1 : contains
NavigtionController1 o-- Shoppinglist1 : calls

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

Shoppinglist1 : name = Kurzeinkauf
Shoppinglist1 : Products = Weizenbrot

@enduml

![](https://i.imgur.com/LzJBUaP.png)