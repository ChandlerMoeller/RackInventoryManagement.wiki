#Directory
* Name
  * STRING
* Image - Background
* Image - Folder
* RackContents
  * List of [Rack](./Data-Structure/#rack)
* DirContents
  * List of [Directory](./Data-Structure/#directory)

#Rack
* Directory
  * INT
* HeatDissipation (BTU/hr)
  * DECIMAL
* Height
  * INT
* Name
  * STRING
* Image - Folder
* List of associated Images
* RU
  * ARRAY of RackItem of size Height
* SystemPower (Watts)
  * DECIMAL

#RackItem
* Asset Tag
  * STRING
* Associated RU
  * ARRAY of associated RU
  * length of array will be the height of the RackItem
* Description
  * STRING
* Direction (Front, Rear)
  * CHAR[1]
* Heat Dissipation
  * OVERRIDES MODEL
  * DECIMAL
* IsMounted
  * BOOLEAN
* Label
  * STRING
* Location (Front/Rear)
  * CHAR[1]
* Model
  * Associated Model
  * Used as default values
* Unmounted RackItems on top [[Rackitem](./Data-Structure/#rackitem)]
* Plug
  * OVERRIDES MODEL
  * List of [[Plug](./Data-Structure/#plug)]
* Port
  * OVERRIDES MODEL
  * List of [[Port](./Data-Structure/#port)]
* SN
  * INT
* System Power
  * OVERRIDES MODEL
  * DECIMAL

#Model
* Category (switch, shelf, cable manager, etc)
  * STRING
* Heat Dissipation
  * DECIMAL
* Model
  * STRING
* Port
  * List of [[Port](./Data-Structure/#port)]
* System Power
  * DECIMAL
* Vendor
  * STRING

#Port
* Label
  * STRING
* PoE
  * BOOLEAN
* Port Speed (TenGig, GigE, FastEthernet, etc)
  * STRING
* Port Type (Fiber/Copper)
  * INT
* Wire
  * [Wire](./Data-Structure/#wire)

#Wire
* Asset Tag
* Connected To [[Rackitem](./Data-Structure/#port), [Rackitem](./Data-Structure/#port)]
* Wire Type (Fiber, Copper)
  * INT

###Fiber
* WireCat (SM, MM)
  * INT
* Microns (50/125, 62.5/125, 9/125)
  * INT
* ConType (LC, SC, ST, ...)
  * CHAR[2]

###Copper
* WireCat (Cat5e, Cat6, ...)
  * CHAR[2]

#Plug
* Label
  * STRING
* OutletType (NEMA 5-20, NEMA L6-30, NEMA L6-15, ...)
  * CHAR[4]
* RackItem
  * INT
