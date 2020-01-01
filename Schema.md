| User       |            |   |
| ------------- |:-------------:| -----:|
| `string`      | email | null: false |
| `string`      | name | null: false |
| `string`      | password_digest | null: false |
| `string`      | session_token |  |
| `index`      | id |  |


| MeetUp       |            |   |
| ------------- |:-------------:| -----:|
| `index`      | id | null: false |
| `datetime`      | time | null: false |
| `string`      | location | null: false |
| `string`      | host | null: false |
| `string`      | attendee |  |
| `integer`      | capacity | null: false |
| `index`      | host_id | null: false |


I feel like I don't need this
| `datetime`      | created_at | null: false |
| `datetime`      | updated_at | null: false |