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
| hometown | string |  |
| current_location | string |  |
| occupation | string |  |
| profile_pic_url | string |  |
| cover_photo_url | string |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `posts`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| body | string | not null |
| author_id | integer | not null, indexed, foreign key (User) |
| image_url | string |  |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `comments`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| body | string | not null |
| author_id | integer | not null, indexed, foreign key (User) |
| post_id | integer | not null, indexed, foreign key (Post) |
| parent_comment_id | integer | indexed, foreign key (Comment) |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `likes`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| liker_id | integer | not null, indexed, foreign key (User) |
| post_id | integer | indexed, foreign key (Post) |
| comment_id | integer | indexed, foreign key (Comment) |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `friends`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| requestor_id | integer | not null, indexed, foreign key (User) |
| receiver_id | integer | not null, indexed, foreign key (User) |
| status | string | not null, included in ['pending','accepted','rejected'] |
| created_at | datetime | not null |
| updated_at | datetime | not null |

## `notifications`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id | integer | not null, primary key |
| creator_id | integer | not null, indexed, foreign key (User) |
| receiver_id | integer | not null, indexed, foreign key (User) |
| type | string | not null, included in ['post','comment','friend request','like'] |
| created_at | datetime | not null |
| updated_at | datetime | not null |