@startuml

title Einkaufsplanung state transition diagram
hide empty description
state "Enter name" as en
state "Main menu" as mm
state "All saved lists" as sl
state "See current list" as cl
state "Enter product category" as pc
state "All available products" as ap
state "See navigation map" as nm
[*] --> mm
mm --> sl : Button "Load" pressed/\nLoad saved lists
mm --> en : Button "Create" pressed/\nShow name dialogue
sl --> cl : List selected/\nLoad selected list
en --> cl : Name submitted/\nCreate new list with name
cl --> nm : Button "Navigation" pressed/\nLoad map
cl --> pc : Button "Add" pressed/\nShow category dialogue
pc --> ap : Category submitted/\nLoad all products from category
ap --> cl : Product selected/\nAdd product to list
cl --> mm : Button "Back" pressed/\nSave list
cl --> [*]
nm --> [*]
mm --> [*]

@enduml

![](https://imgur.com/a/ee0aaFj.png)