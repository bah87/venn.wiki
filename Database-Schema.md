## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| session_token | string | not null, unique, indexed |
| password_digest | string | not null |
| email | string | not null, unique, indexed |
| first_name | string | not null |
| last_name | string | not null |
| birth_date | date |  |
| gender | string |  |
| location | string |  |
| profile_pic_url | string |  |
| cover_photo_url | string |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `posts`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| body |  |  |
| author_id |  |  |
| image_url |  |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `comments`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
|  |  |  |
|  |  |  |
|  |  |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `likes`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
|  |  |  |
|  |  |  |
|  |  |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `friends`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
|  |  |  |
|  |  |  |
|  |  |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `notifications`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
|  |  |  |
|  |  |  |
|  |  |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |