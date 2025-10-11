# API

### `/dictionary/word/add`

Adds a word to the dictionary.

#### Request

| Field         | Type   | Required | Description         |
|---------------|--------|----------|---------------------|
| `article`     | string | ✅      | Article for the word |
| `word`        | string | ✅      | The word itself      |
| `translation` | string | ❌      | Translation          |

#### Response

Contains no body.

| Code            | Description                                                                    |
|-----------------|--------------------------------------------------------------------------------|
| 200 OK          | The word was successfully added                                                |
| 400 Bad Request | The request wasn't parsed correctly or addition of the word was not successful |

- If a word already exists (the word **and** its translation coincide), then it it skipped. The return status code is 200.
