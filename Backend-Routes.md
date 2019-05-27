# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `projects`
+ `GET /api/projects` - returns relevant projects(owned or backed) (filtered by `data`/`params`)
+ `GET /api/projects/:id` - returns a project
+ `POST /api/projects` - creates a project
+ `PATCH /api/projects/:id` - edit a project
+ `DELETE /api/projects/:id` - remove a project
+ `PATCH /api/projects/:id/backed_amount` - change backed amount 

## `categories`
+ `GET /api/categories` - returns relevant categories (filtered by `data` / `params`)
+ `POST /api/categories` - creates a category
+ `DELETE /api/categories/:id` - deletes a category

### `likes`
+ `POST /api/projects/:project_id/likes` - like a project
+ `DELETE /api/projects/:project_id/likes` - unlike a project

Note: likes does not include a `GET` route because we will have these routes render the `api/projects/show.json.jbuilder` view. See [Sample State](sample-state).