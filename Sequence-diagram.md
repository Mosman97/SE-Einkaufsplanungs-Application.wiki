@startuml

title "LoadList Activity - Sequence Diagram"

actor User

User -> LoadListActvity : OnCreate()

activate LoadListActvity

LoadListActvity -> LoadListActvity : SetContentView(layout)

LoadListActvity -> Toolbar : toolbar = findViewByID
Activate Toolbar
LoadListActvity <- Toolbar

LoadListActvity -> LoadListActvity : SetActionToolbar()

LoadListActvity -> mItems : mItems = loadListNames()
activate mItems
LoadListActvity <- mItems

LoadListActvity -> LoadListActvity : mItemsView = findViewByID

LoadListActvity -> adapter : adapter = LoadListAdapter(this, mItems)
activate adapter
LoadListActvity <- adapter
LoadListActvity -> LoadListActvity : mListViewAdapter = adapter

deactivate adapter
deactivate Toolbar 
deactivate mItems

User <- LoadListActvity 


![](https://i.imgur.com/dyArvGH.png)