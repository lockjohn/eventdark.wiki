`users`
---
| Column name | Data type | Details |
|-------------|:---------:|--------:|
`id`|integer    | not null, primary key |
`username` | string |not null, indexed
`email` | string | not null, indexed, unique
`password_digest` | string | not null
`session_token` | string | not null, indexed, unique
`description` | text |
`created_at` | datetime | not null
`updated_at` | datetime | not null

associations: 
* `has_many :tickets` 
* `has_many :events`
* `has_many :bookmarks`
* `has_many :followings`

---
`events`
---
| Column name | Data type | Details |
|-------------|:---------:|--------:|
`id`|integer    | not null, primary key
`event_name`|string|not null, indexed
`organizer_id`|integer|not null, indexed, unique to event_name
`date`|datetime|not null
`time`|datetime|not null
`location`|string|not null
`description`|text|not null
`price`|float|not null
`capacity`|integer|not null
`event_type`|string |not null, input from preselected list
`category`|string |not null, input from preselected list
`created_at` | datetime | not null
`updated_at` | datetime | not null

associations: 
* `belongs_to :organizer` foreign key: `organizer_id`
* `has_many :registrations`
* `has_many :bookmarks`

---
`registrations`
---
| Column name | Data type | Details |
|-------------|:---------:|--------:|
`event_id`|integer|not null, indexed
`attendee_id`|integer|not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

associations: 
* `belongs_to :event` foreign key: `event_id`  
* `belongs_to :attendee` foreign key: `attendee_id` (ref users)

---
`bookmarks`
---
| Column name | Data type | Details |
|-------------|:---------:|--------:|
`event_id`|integer|not null, indexed
`user_id`|integer|not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null

associations: 
* `belongs_to :event` foreign key: `event_id`  
* `belongs_to :user` foreign key: `user_id` 

---
`followings`
---
| Column name | Data type | Details |
|-------------|:---------:|--------:|
`organizer_id`|integer|not null, primary key
`follower_id`|integer|not null, indexed
`created_at` | datetime | not null
`updated_at` | datetime | not null
---
associations: 
* `belongs_to :organizer` foreign key: `organizer_id`  
* `belongs_to :follower` foreign key: `follower_id` 

