CRM для строительных компаний.

1. [1](#user) Админ добавляет пользователя и назначает ему роль (owner). На почту пользователя отправляется пароль.
2. Пользователь заходит как **owner** и добавляет компанию (пока только один).
3. После этого добавляет Объект и планировки.
4. К объекту добавляет строение
5. К строению добавляет подъезды

## User 
### table
* `company_id` is it really needed?
* `parent_id` if user's role is **owner** then he can add **managers**, so **manager** user's `parent_id` would be **owner** user's `id` that added him
* d