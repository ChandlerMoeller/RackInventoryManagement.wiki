#Directory
* Name
  * STRING
* Image - Background
* Image - Folder
* Contents - Rack
  * List of [Rack](./Data-Structure/#rack)
* Contents - Directory
  * List of [Directory](./Data-Structure/#directory)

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

#RU
* Associated RackItems
  * List of RackItems [[Rackitem](./Data-Structure/#rackitem)]
  * NULL if nothing is in RU

#RackItem
* Model
  * Associated Model
* Associated RU
  * ARRAY of associated RU
  * length of array will be the height of the RackItem
* Label
  * STRING
* Asset Tag
  * STRING
* Description
  * STRING
* Direction (Front, Rear)
  * CHAR[1]
* Unmounted RackItems on top [[Rackitem](./Data-Structure/#rackitem)]
* Location (Front/Rear)
  * CHAR[1]

* System Power
  * OVERRIDES MODEL
  * DECIMAL
* Heat Dissipation
  * OVERRIDES MODEL
  * DECIMAL
* Associated Plugs 
  * OVERRIDES MODEL
  * List of [[Plug](./Data-Structure/#plug)]
* Associated Ports
  * OVERRIDES MODEL
  * List of [[Port](./Data-Structure/#port)]

#Model
* Model
  * STRING
* Category (switch, shelf, cable manager, etc)
  * STRING
* System Power
  * DECIMAL
* Heat Dissipation
  * DECIMAL
* Associated Plugs 
  * List of [[Plug](./Data-Structure/#plug)]
* Associated Ports
  * List of [[Port](./Data-Structure/#port)]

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
* Connected To [[Rackitem](./Data-Structure/#port), [Rackitem](./Data-Structure/#port)]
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
