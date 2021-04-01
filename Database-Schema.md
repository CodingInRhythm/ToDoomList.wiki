## **Database Schema**

***
### **Here is what our villain table will look like:**
***
### **Villains**
| Column name     | Data type | Details                                |
|-----------------|-----------|----------------------------------------|
| id              | integer   | not null, primary key, auto-increment  |
| first_name      | string    | not null                               |
| last_name       | string    | not null                               |
| username        | string    | not null, unique                       |
| email           | string    | not null, unique                       |
| hashed_password | string    | not null                               |
| created_at      | datetime  | not null                               |
| updated_at      | datetime  | not null                               |

***
### **Schemes**
| Column Name | Data Type | Details                     |
|-------------|-----------|-----------------------------|
| id          | int       | primary key, auto-increment |
| name        | varchar   | not null, unique            |
| villain_id  | int       | not null, foreign key       |
| created_at  | timestamp | not null                    |
| updated_at  | timestamp | not null                    |
* `villain_id` references `villains table`
***
### Ploys table
***
| column name | data type | details                               |
|-------------|-----------|---------------------------------------|
| id          | integer   | not null, primary key, auto-increment |
| name        | string    | not null                              |
| description | string    |                                       |
| completed   | boolean   | default: false                        |
| due_at      | datetime  | not null                              |
| scheme_id   | integer   | not null, foreign key                 |
| created_at  | datetime  | not null                              |
| updated_at  | datetime  | not null                              |
* `scheme_id` references `scheme table`
***