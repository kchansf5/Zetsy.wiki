## **Users**

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key, unique
username | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

* Index on `username, unique: true`
* Index on `session_token, unique: true`

## **Products**

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key, unique
user_id | integer | not null, indexed, foreign key
product_name | string | not null
description | string | not null
price | float | not null
image_url | string | not null
created_at | datetime | not null
updated_at | datetime | not null

* Index on `user_id`
* Index on `product_name`
* Index on `[user_id, product_name], unique: true`
* `user_id` references `User`

## **Shopping Cart Items**

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key, unique
user_id | integer | not null, indexed, foreign key
product_id | integer | not null, indexed, foreign key | string | not null, indexed, unique
quantity | integer | not null
created_at | datetime | not null
updated_at | datetime | not null

* Index on `[user_id, product_id], unique: true`
* `product_id` references `Product`
* `user_id` references `User`

## **Comments/Reviews**

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key, unique
user_id | integer | not null, indexed, foreign key
product_id | integer | not null, indexed, foreign key | string | not null, indexed, unique
comment | string | not null
rating | integer | not null
created_at | datetime | not null
updated_at | datetime | not null

* Index on `[user_id, product_id], unique: true`
* `product_id` references `Product`
* `user_id` references `User`

