# Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `username, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
  
## `projects`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | integer   | not null, primary key          |
| `title`              | string    | not null                       |
| `subtitle`           | string    | not null                       |
| `creator_id`         | integer   | not null, indexed, foreign key |
| `category_id`        | integer   | not null, indexed, foreign key |
| `subcategory_id`        | integer   | not null, indexed, foreign key |
| `description`        | varchar   | not null                       |
| `risks`              | varchar   | not null                       |
| `url`                | string    |                                |
| `faqs`               | varchar   | not null                       |
| `length`             | integer   | not null                       |
| `amount_received`    | integer   | not null                       |
| `goal`               | integer   | not null                       |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `creator_id` references `users`
+ index on `creator_id`
+ `category_id` references `categories`
+ index on `category_id`
+ `subcategory_id` references `subcategories`
+ index on `subcategory_id`
  
## `backers`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `user_id`         | integer   | not null, indexed, foreign key |
| `project_id`      | integer   | not null, indexed, foreign key | 
| `pledged_amount`  | integer   | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+ `project_id` references `projects`
+ index on `[:user_id, :project_id], unique: true`

// We don't need a separate index for `project_id` or `user_id` because the first index adds it for us.

## `categories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `subcategories`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `name`            | string    | not null                       |  
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

## `rewards`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `project_id`      | integer   | not null, indexed, foreign key |  
| `minimum_value`   | integer   | not null                       |
| `title`           | string    | not null                       |
| `items`           | string    |                                |
| `quantity`        | integer   |                                |
| `start_time`      | datetime  |                                |
| `end_time`        | datetime  |                                |           
| `description`     | string    | not null                       |                       
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `project_id` references `projects`

+ index on `[:project_id, :project], unique: true`

//bonus
## `likes`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | integer   | not null, primary key          |
| `project_id`      | integer   | not null, indexed, foreign key |  
| `user_id`         | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `project_id` references `projects`
+ `backer_id` references `users`
+ index on `[:project_id, :project], unique: true`