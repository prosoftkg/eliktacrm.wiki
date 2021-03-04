Below is main tables of project:
![Object tables](https://i.ibb.co/c69cvPh/Screen-Shot-2021-03-04-at-12-26-17.png)
[Source](https://dbdiagram.io/d/60407319fcdcb6230b22817d)

Above each table has more fields, short version was made for simplicity. Below explanation is given for some fields of tables.

## Object
* `base_dollar_price`, `base_som_price` base price for square meter in this object.
* `city` city_id (0 - Bishkek, 1 - Osh) constants from `Object` model
* `due_quarter` (1-4), `due_year` quarter and year of object finish

## Building
* `title` title of building like 'Блок-Б'
* `address` each build of an object might have different addresses like Chuy 12, Chuy 12b, Chuy 12/3 etc. So address field is given here and not in `object` table
* `stores_amount` amount of stores (floors) in the building

## Entry (Подъезд)
* `number` number of entry like '1' which will be shown as 'Подъезд 1'
* `apartment_amount` amount of apartments in this entry

## Apartment
* `status` ?
* `number` number of apartment (Номер квартиры)
* `client` ?
* `manager` ?
* `dollar_price` price 