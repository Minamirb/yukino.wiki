# model設計

## User

|名前      |型        |
|---------|----------|

## Auth

|名前               |型        |
|------------------|----------|
|provider          |string    |
|uid               |string    |
|credentials_token |string    |
|credentials_secret|string    |
|user              |references|


## Question

|名前      |型        |
|---------|----------|
|user     |references|
|content  |string    |
|latitude |float     |
|longitude|float     |

## Answer

|名前     |型        |
|--------|----------|
|user    |references|
|question|references|
|content |string    |

