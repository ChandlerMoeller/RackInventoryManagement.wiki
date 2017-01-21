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
  * CHAR[1]
* System Power
  * DECIMAL
* Heat Dissipation
  * DECIMAL
* Associated Plugs 
  * List of [[Plug](./Data-Structure/#plug)]

#Ports
* Port Amount
  * INT
* Port Type (Fiber/Copper)
  * INT
* Port Speed (TenGig, GigE, FastEthernet, etc)
  * STRING
* PoE
  * BOOLEAN
* Connected Wire Array [([Wire](./Data-Structure/#wire), label)]

#Wire
* Asset Tag
* Connected To [[Rackitem](./Data-Structure/#rackitem), [Rackitem](./Data-Structure/#rackitem)]
* Wire Type (Fiber, Copper)
  * INT

###Fiber
* Wire Type (SM, MM)
  * INT
* Microns (50/125, 62.5/125, 9/125)
  * INT
* Connector Type (LC, SC, ST, ...)
  * CHAR[2]

###Copper
* Wire Type (Cat5e, Cat6, ...)
  * CHAR[2]

#Plug
* Label
  * STRING
* Outlet Plug Type (NEMA 5-20, NEMA L6-30, NEMA L6-15, ...)
  * CHAR[4]
