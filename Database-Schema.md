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
