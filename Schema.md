## `users` 

**Column Name** | **Data Type**  | **Details**
------------ | ------------- | ------------ 
`id` | `integer` | `not null, primary key` |
`username` | `string` | `not null, indexed, unique` |
`email` | `string` |`not null, indexed, unique`  |
`password_digest` | `string` | `not null` |
`preferences` | `map` | `not null` |
`created_at` | `datetime` | `not null` |
`updated_at` | `datetime` | `not null` |
