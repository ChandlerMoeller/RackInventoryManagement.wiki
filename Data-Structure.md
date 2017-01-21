#Directory
* Name
* Image - Background
* Image - Folder
* List of [Rack](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#rack) and [Directory](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#directory)

#Rack
* Name
* Image - Folder
* List of associated Images
* Height
* List of RU [RU]
* Rack System Power (Watts)
* Rack Heat Dissipation (BTU/hr)

* List of Rus [[Rackitem](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#ru)]
* List of inaccessible RUs

#RU
* List of RackItems [[Rackitem](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#rackitem)]

#RackItem
* Model
* RU []
* Label
* Asset Tag
* Description
* Direction (Front, Rear)
* Category (switch, shelf, cable manager, etc)
* Unmounted RackItems on top [[Rackitem](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#rackitem)]
* Location (Front/Rear)
* System Power
* Heat Dissipation
* List of Plugs [[Plug](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#plug)]

#Ports
* Port Amount
* Port Type (Fiber/Copper)
* Port Speed (TenGig, GigE, FastEthernet, etc)
* PoE (T/F)
* Connected Wire Array [([Wire](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#wire), label)]

#Wire
* Asset Tag
* Connected To [[Rackitem](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#rackitem), [Rackitem](https://github.com/ChandlerMoeller/RackInventoryManagement/wiki/Data-Structure#rackitem)]

* Wire Type (Fiber, Copper)

###Fiber
* Wire Type (SM, MM)
* Microns (50/125, 62.5/125, 9/125)
* Connector Type (LC, SC, ST, ...)

###Copper
* Wire Type (Cat5e, Cat6, ...)

#Plug
* Label
* Outlet Plug Type (NEMA 5-20, NEMA L6-30, NEMA L6-15, ...)
