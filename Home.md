CRM для строительных компаний.

1. Админ добавляет пользователя и назначает ему роль (owner). На почту пользователя отправляется пароль.
2. Пользователь заходит как **owner** и добавляет компанию (пока только один).
3. После этого добавляет Объект и планировки.
4. К объекту добавляет строение
5. К строению добавляет подъезды указывая количество квартир в этаже (`entry.apartment_amount`)
6. Появляется таблица квартир. Можно выбирать квартиры и назначать на них планировку (`apartment.plan_id`)

Below is a relation of main tables:
![Object tables](https://i.ibb.co/c69cvPh/Screen-Shot-2021-03-04-at-12-26-17.png)
[Source](https://dbdiagram.io/d/60407319fcdcb6230b22817d)

<iframe width="560" height="315" src='https://dbdiagram.io/embed/60407319fcdcb6230b22817d'> </iframe>

Above each table has more fields, short version was made for simplicity. Below explanation is given for some fields of tables.

### User 
* `company_id` is it really needed?
* `parent_id` if user's role is **owner** then he can add **managers**, so **manager** user's `parent_id` would be **owner** user's `id` that added him

### Object
* `base_dollar_price`, `base_som_price` base price for square meter in this object.
* `city` city_id (0 - Bishkek, 1 - Osh) constants from `Object` model

### Building
* `title` title of building like 'Блок-Б'
* `address` each build of an object might have different addresses like Chuy 12, Chuy 12b, Chuy 12/3 etc. So address field is given here and not in `object` table
* `stores_amount` amount of stores (floors) in the building
* `due_quarter` (1-4), `due_year` quarter and year of building finish
* `is_ready` build is finished and clients can start living (сдан в эксплуатацию)

### Entry (Подъезд)
* `apartment_amount` amount of apartments in each floor (was intended in each entry, but code was given in each floor)
* `number` entry number, will become Подъезд#

### Apartment
* `status` constant value from `Apartment` model (null - default, 0 - returned or default, 1 - booked, 2 - reserved, 3 - sold)
* `dollar_price`, `som_price` if apt has a custom price it will be given here (total price)
* room count will not be given here, it will be on `plan` table

### Plan
* `area` total area in sqr m
* `rooms` title of rooms and their areas in json format
* `room_count` number of rooms per plan
* `owner_id`, `company_id` not sure if both of them needed, maybe one of them can be dropped

## building/view
* Every apartment is drawn as blue rectangles containing info about area (S), apartment number (#), room amount (green circle) and total price.
* Select one or several rectangles by clicking it, the side menu will appear:\
**Планировка** - assign a plan (`apartment.plan_id`);\
**Резерв** - reservation (not for sale), (`apartment.status`=2);\
**Корректировка цен** - value that will be added to total price, if negative value is given it will be reduced from total price. Final price is saved in `apartment.dollar_price` and `apartment.som_price`

## Adding apartment
Go to Объекты (object/own) -> select an object -> select a building -> building/view opens -> добавить подъезд (entry/create)\
In the `Entry.afterSave` apartment is inserted
