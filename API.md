# Apartments
## index 
link: `crm.prosoft.kg/api/apartments`

fields:
* `id` _int_
* `user_id` _int_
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
* `comfort_class` int, <a id='yoba'>`[0 => 'Эконом', 10 => 'Комфорт', 20 => 'Комфорт+', 30 => 'Бизнес', 40 => 'Премиум']`</a>

## view 
get: `crm.prosoft.kg/api/apartment/detail?id=`
* `id` _int_
* `object_description` _string_ description with html tags
* `company_info` _string_ description with html tags
* `rooms_info` _map_ of _string_:_string_ name of rooms with areas
* `similar` _list_ of _map_ each map contains `id` and `img`

## filter
params:
* `city_id` 0 = bishkek, 1 = osh
* `room_count` room number, can use comma for multi select (ex: room_count=1,2)
* `area_min`, `area_max` int
* `price_min`, `price_max` int usd, `price_per_sq` = 1 means search per square meter, `price_per_sq` = 0 or no `price_per_sq` means search for total price. `price_max` with `price_per_sq`=1 ignores `base_dollar_price_custom` in `apartment` table
* `floor` floor number, can use comma for multi select (ex: floor=1,2)
* `comfort_class` comfort_class number, can use comma for multi select (ex: comfort_class=0,10) [look up](#yoba) for indexes 
* `due_year` can use comma for multi select (ex: due_year=1,2021,2022) due_year=1 is **Сдан**
* `company_id` id of company, can use comma for multi select (ex: company_id=1,2). List of companies can be accessed on `crm.prosoft.kg/api/apartment/companies`
* `object_id` id of object, can use comma for multi select (ex: object_id=1,2). List of objects can be accessed on `crm.prosoft.kg/api/apartment/objects`

count: `crm.prosoft.kg/api/apartment/filter-count` (params like above)\
companies:`crm.prosoft.kg/api/apartment/companies`\
objects:`crm.prosoft.kg/api/apartment/objects`

## favorites
post: `crm.prosoft.kg/api/apartment/fav`, auth_key is needed in header\
body: apartment_id  
returns: 1 or 0 (1 for saved, 0 for deleted) 

get: `crm.prosoft.kg/api/apartment/favs`, auth_key is needed in header\
returns: list of apartments (lika in apartments/index above)

*Subscription*   
post: `crm.prosoft.kg/api/apartment/fav`, auth_key is needed in header\
body: url,title  
returns: id 

post: `crm.prosoft.kg/api/apartment/delete-fav`, auth_key is needed in header\
body: id  
returns: 1 or null 

# User
Get firebase id from phone auth and send to below link with phone number\
post: `crm.prosoft.kg/api/page/auth`\
body: `firebase_id` string, `phone` string (+996...)\
returns: `id` int (user id), `auth_key` string

**Edit name**\
post: `crm.prosoft.kg/api/page/edit`, auth_key is needed in header\
body: name  
returns: true or false  


