# Users

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      | integer    | not null, primary key     |
|    username | string     | not null, unique  |
| hashedPassword | string.binary | not null, unique
| email |  string | not null, indexed, unique|
| created_at | datetime | not null|
| updated_at | datetime | not null|

# Clips

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
|   title     |  string    | not null |
| description |  string    | not null|
| userId      |  integer   | not null, foreign Key |
| clipUrl      |  string   | not null|
| created_at | datetime | not null|
| updated_at | datetime | not null|

# Comments

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
| description |  string    | not null|
| userId      |  integer   | not null, foreign Key |
| clipId | integer | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|

# Likes

| __Column Name__ | __Data type__ | __Details__ |
|-------------|------------|------------|
|     id      |  integer   | not null, primary key     |
| clipId |  integer | not null, foreign key|
| userId | integer | not null, foreign Key |
| created_at | datetime | not null|
| updated_at | datetime | not null|
