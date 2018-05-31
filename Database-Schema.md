## **Users**

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key, unique
username | string | not null, indexed, unique
password_digest | string | not null
session_token | string | not null, indexed, unique

## **Products**

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key, unique
user_id | integer | not null, indexed, foreign key
product_name | string | not null
description | string | not null
price | float | not null
image_url | string | not null

## **Shopping Cart Items**

| Column        | Data Type     | Details       |  
| ------------- | ------------- | ------------- |
id | integer | not null, primary key, unique
user_id | integer | not null, indexed, foreign key
product_id | integer | not null, indexed, foreign key | string | not null, indexed, unique
quantity | integer | not null



