| User       |            |   |
| ------------- |:-------------:| -----:|
| `string`      | email | null: false |
| `string`      | name | null: false |
| `string`      | password_digest | null: false |
| `string`      | session_token |  |


| MeetUp       |            |   |
| ------------- |:-------------:| -----:|
| `index`      | id | null: false |
| `datetime`      | time | null: false |
| `string`      | location | null: false |
| `string`      | host | null: false |
| `string`      | attendee |  |
| `integer`      | capacity | null: false |
| `datetime`      | created_at | null: false |
| `datetime`      | updated_at | null: false |
| `index`      | host_id | null: false |
| `index`      | attendee_id |  |