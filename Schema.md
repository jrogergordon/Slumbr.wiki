# Postgres Database Schema

### ```users```

************************************************************************************

| column name           | data type | details                   |
|-----------------------|-----------|---------------------------|
| ```id```              | integer   | not null, primary key     |
| ```username```        | string    | not null, indexed, unique |
| ```email```           | string    | not null, indexed
| ```password_digest``` | string    | not null                  |
| ```session_token```   | string    | not null, indexed, unique |
| ```created_at```      | datetime  | not null                  |
| ```updated_at```      | datetime  | not null                  |
* index on ```username, unique: true```
* index on ```session_token, unique: true```
* ```has_many posts```
* ```has_many likes```

###  ```posts```
**************************************************************************************
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | integer   | not null, primary key          |
| ```content```    | string    | not null, indexed, unique      |
| ```author_id```  | integer   | not null, indexed, foreign key |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |
* ```author_id``` references ```users```
* index on ```author_id```
* ```belongs_to author```
* ```has_many likes```



### ```likes```
**************************************************************************************
| column name      | data type | details                        |
|------------------|-----------|--------------------------------|
| ```id```         | integer   | not null, primary key          |
| ```liker_id```   | integer   | not null, indexed, foreign key |
| ```post_id```    | integer   | not null, indexed, foreign key |
| ```created_at``` | datetime  | not null                       |
| ```updated_at``` | datetime  | not null                       |
* ```liker_id``` refrences ```users```
* ```post_id``` refrences ```posts```
* ```belongs to liker```
* ```belongs to post```
* index on ```[:post_id, :liker_id], unique: true```
