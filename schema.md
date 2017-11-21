# Schema
## `users`
| column name | data type | details |
|-------------|-----------|---------|
|    `id`     | integer   | not null, primary key |
|    `first_name`     | string   | not null |
|    `last_name`     | string   | not null |
|    `email`     | string   | not null, indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `events`
| column name | data type | details |
|-------------|-----------|---------|
|    `id`     | integer   | not null, primary key |
|    `event_name`     | string   | not null |
|    `date`     | datetime   | not null |
|    `details`     | string   | not null, indexed, unique |
| `venue_id` | string | not null |
| `category_id` | string | not null, indexed, unique |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `likes` 
| column name | data type | details |
|-------------|-----------|---------|
|    `id`     | integer   | not null, primary key |
|    `user_id`     | integer   | not null |
|    `event_id`     | integer   | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `tickets`
| column name | data type | details |
|-------------|-----------|---------|
|    `id`     | integer   | not null, primary key |
|    `seller_id`     | integer   |  |
|    `event_id`     | integer   | not null |
|    `buyer_id`     | integer   |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `venues`
| column name | data type | details |
|-------------|-----------|---------|
|    `id`     | integer   | not null, primary key |
|    `name`     | integer   | not null |
|    `location`     | string   | not null |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `categories`
| column name | data type | details |
|-------------|-----------|---------|
|    `id`     | integer   | not null, primary key |
|    `name`     | integer   |  |
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |

## `event_categories`
| column name | data type | details |
|-------------|-----------|---------|
|    `id`     | integer   | not null, primary key |
|    `event_id`     | integer   | not null |
| `category_id` | integer | not null
| `created_at` | datetime | not null |
| `updated_at` | datetime | not null |



