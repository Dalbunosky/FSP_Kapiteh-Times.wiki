| User       |            |   |
| ------------- |:-------------:| -----:|
| `string`      | email | null: false |
| `string`      | nickname | null: false |
| `string`      | first_name | |
| `string`      | last_name | |
| `string`      | home_city | null: false |
| `boolean`      | email_subscription | null: false |
| `string`      | password_digest | null: false |
|`integer`|phone| |
|`string`| admin| |
| `string`      | session_token |  |
| `index`      | id |  |


| MeetUp       |            |   |
| ------------- |:-------------:| -----:|
| `index`      | id | null: false |
| `date`      | time | null: false |
| `time`      | time | null: false |
| `string`      | location | null: false |
| `string`      | host | null: false |
| `string`      | attendee |  |
| `integer`      | capacity | null: false |
| `index`      | host_id | null: false |

### Later on
| Review       |            |   |
| ------------- |:-------------:| -----:|
| `index`      | id | null: false |
| `datetime`      | time | null: false |
| `string`      | body | null: false |
| `index`      | host_id | null: false |