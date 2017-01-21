#Directory
* Name
  * STRING
* Image - Background
* Image - Folder
* Contents
  * List of [Rack](./Data-Structure/#rack) and [Directory](./Data-Structure/#directory)

#Rack
* Name
  * STRING
* Image - Folder
* List of associated Images
* Height
  * DECIMAL
* RU
  * ARRAY of RU of size Height
* Rack System Power (Watts)
  * DECIMAL
* Rack Heat Dissipation (BTU/hr)
  * DECIMAL

* List of Rus [[Rackitem](./Data-Structure/#rackitem)]
* List of inaccessible RUs

#RU
* List of RackItems [[Rackitem](./Data-Structure/#rackitem)]

#RackItem
* Model
* RU []
* Label
* Asset Tag
* Description
* Direction (Front, Rear)
* Category (switch, shelf, cable manager, etc)
* Unmounted RackItems on top [[Rackitem](./Data-Structure/#rackitem)]
* Location (Front/Rear)
* System Power
* Heat Dissipation
* List of Plugs [[Plug](./Data-Structure/#plug)]

#Ports
* Port Amount
* Port Type (Fiber/Copper)
* Port Speed (TenGig, GigE, FastEthernet, etc)
* PoE (T/F)
* Connected Wire Array [([Wire](./Data-Structure/#wire), label)]

#Wire
* Asset Tag
* Connected To [[Rackitem](./Data-Structure/#rackitem), [Rackitem](./Data-Structure/#rackitem)]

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
