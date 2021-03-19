# Apartments
## index 
link: `crm.prosoft.kg/api/apartments`

fields:
* `id` _int_
* `dollar_price` _int_ price for whole apartment is usd
* `som_price` _int_ price for whole apartment is kgs
* `floor` _int_ number of floor
* `floors` _int_ number of total floors in this building
* `city_id` _int_ 0=bishkek, 1=osh
* `room_count` _int_ number of rooms
* `area` _double_ total area in square meters
* `object_title` _string_ title of the object
* `base_dollar_price` _double_ dollar price per square meter
* `due` _string_ due date of object completion ex: "3 кв. 2022" which means "3 квартал 2022"
* `address` _string_ address of building
* `company` _string_ name of construction company
* `pay_months` _int_ number of month you can pay (рассрочка)
* `images` _list_ of strings of images, relative url

## view 
link: `crm.prosoft.kg/api/apartment/detail?id=`
* `id` _int_
* `object_description` _string_ description with html tags
* `company_info` _string_ description with html tags
* `rooms_info` _map_ of _string_:_string_ name of rooms with areas
* `similar` _list_ of _map_ each map contains `id` and `img`

## filter
params:
* `city_id` 0 = bishkek, 1 = osh
* `rooms` room number, can use comma for multi select (ex: rooms=1,2)
* `area_min`, `area_max` int
* `price_min`, `price_max` int usd, `price_per_sq` = 1 means search per square meter, `price_per_sq` = 0 or no `price_per_sq` means search for total price. `price_max` with `price_per_sq`=1 ignores `base_dollar_price_custom` in `apartment` table
