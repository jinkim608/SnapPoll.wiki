##REST API (Node.js + Express module)

####API v1 Endpoint
http://snappoll.herokuapp.com/api

####Poll

######GET /poll
Retrieve all polls in the table

Example request: http://snappoll.herokuapp.com/api/poll

Response format:
````
[{
    "poll_id": [Integer, table-generated],
    "creator_id":  [String, username(email)],
    "question":  [String],
    "poll_timestamp":  [Timestamp with timezone, in Postgres],
    "active":  [Boolean],
    "multiple_response_allowed":  [Boolean],
    "reference_url":  [String],
    "reference_delete_hash":  [String],
    "title":  [String]
}]
````

Example result:
````
[{
    "poll_id":  1,
    "creator_id":   "user@email.com",
    "question":   "What is your favorite restaurant?",
    "poll_timestamp":   "2014-12-02T23:00:53.863Z",
    "active":  true,
    "multiple_response_allowed":  false,
    "reference_url":   "http://lib.nu/g/m_dg_atlanta_02.gif",
    "reference_delete_hash":   "h3M2zl9",
    "title":   "Restaurant survey"
}]
````

###### GET /poll/:poll_id
Retrieve a poll with the passed in poll_id

Example request: http://snappoll.herokuapp.com/api/poll/1

Response format:
````
{
    "poll_id":  [Integer, table - generated],
    "creator_id":  [String, username(email)],
    "question":  [String],
    "poll_timestamp":  [Timestamp with timezone, in Postgres],
    "active":  [Boolean],
    "multiple_response_allowed":  [Boolean],
    "reference_url":  [String],
    "reference_delete_hash":  [String],
    "title":  [String]
}
````

Example result:
````
{
    "poll_id":  1,
    "creator_id":   "user@email.com",
    "question":   "What is your favorite restaurant?",
    "poll_timestamp":   "2014-12-02T23:00:53.863Z",
    "active":  true,
    "multiple_response_allowed":  false,
    "reference_url":   "http://lib.nu/g/m_dg_atlanta_02.gif",
    "reference_delete_hash":   "h3M2zl9",
    "title":   "Restaurant survey"
}
````

######GET /poll/my/:user_id

Retrieve all polls where poll creator matches user_id(work in progress)

Example request: http://snappoll.herokuapp.com/api/poll/my/user@email.com

Response format:
````
[{
    "poll_id":  [Integer, table - generated],
    "creator_id":  [String, username(email)],
    "question":  [String],
    "poll_timestamp":  [Timestamp with timezone, in Postgres],
    "active":  [Boolean],
    "multiple_response_allowed":  [Boolean],
    "reference_url":  [String],
    "reference_delete_hash":  [String],
    "title":  [String]
}]
````

Example result:
````
[{
    "poll_id":  1,
    "creator_id":   "user@email.com",
    "question":   "What is your favorite restaurant?",
    "poll_timestamp":   "2014-12-02T23:00:53.863Z",
    "active":  true,
    "multiple_response_allowed":  false,
    "reference_url":   "http://lib.nu/g/m_dg_atlanta_02.gif",
    "reference_delete_hash":   "h3M2zl9",
    "title":   "Restaurant survey"
}]
````

######GET /poll/invited/:user_id
Retrieve all polls I am invited to(work in progress)

Example request: http://snappoll.herokuapp.com/api/poll/invited/user@email.com

Response format:
````
[{
    "poll_id":  [Integer, table - generated],
    "creator_id":  [String, username(email)],
    "question":  [String],
    "poll_timestamp":  [Timestamp with timezone, in Postgres],
    "active":  [Boolean],
    "multiple_response_allowed":  [Boolean],
    "reference_url":  [String],
    "reference_delete_hash":  [String],
    "title":  [String]
}]
````

Example result:
````
[{
    "poll_id":  1,
    "creator_id":   "friend@email.com",
    "question":   "What is your favorite restaurant?",
    "poll_timestamp":   "2014-12-02T23:00:53.863Z",
    "active":  true,
    "multiple_response_allowed":  false,
    "reference_url":   "http://lib.nu/g/m_dg_atlanta_02.gif",
    "reference_delete_hash":   "h3M2zl9",
    "title":   "Restaurant survey"
}]
````

###### POST /poll
Create a new poll

Example request: http://snappoll.herokuapp.com/api/poll

Request parameter:

| param key                 | type    | description                                                                       |
|---------------------------|---------|-----------------------------------------------------------------------------------|
| creator_id                | String  | current user_id (email)                                                           |
| question                  | String  | a question text for the poll                                                      |
| title                     | String  | (optional) a title text for the poll, in Android client, there is a default value |
| multiple_response_allowed | Boolean | allow one respondent to indicate multiple responses                               |
| reference_url             | String  | url to the visual reference (anonymous image upload on Imgur from Android client) |
| reference_delete_hash     | String  | (optional) a hash,value required to delete the anonymous upload image on Imgur    |

Example result:
````
{
    "poll_id": 21,
    "creator_id": "user",
    "question": "What is your favorite menu?",
    "poll_timestamp": "2014-12-11T22:28:12.440Z",
    "active": true,
    "multiple_response_allowed": false,
    "reference_url": "http://image_url.jpg",
    "reference_delete_hash": "",
    "title": "Food survey"
}
````

######DELETE /poll/:poll_id
Delete the poll that matches poll_id

Example request: http://snappoll.herokuapp.com/api/poll/21

Example result(work in progress)
````
{
}
````