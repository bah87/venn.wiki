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
|  |  |  |
|  |  |  |
|  |  |  |

## `comments`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
|  |  |  |
|  |  |  |
|  |  |  |

## `likes`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
|  |  |  |
|  |  |  |
|  |  |  |

## `friends`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
|  |  |  |
|  |  |  |
|  |  |  |

## `notifications`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
|  |  |  |
|  |  |  |
|  |  |  |