# API

## List of endpoints

- `POST /dictionary/word/add`
- `POST /dictionary/word/edit`
- `DELETE /dictionary/word/delete`
- `GET /dictionary/list`
- `GET /dictionary/getRandom`
- `POST /dictionary/upload`

## Endpoints description

### `POST /dictionary/word/add`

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

### `POST /dictionary/word/edit`

Edits the word. One can change article, word or its translation.

#### Request

| Field         | Type   | Required | Description              |
|---------------|--------|----------|--------------------------|
| `id`          | uint64 | ✅      | Word ID                  |
| `article`     | string | ❌      | New article for the word |
| `word`        | string | ❌      | Changed word itself      |
| `translation` | string | ❌      | Changed translation      |

#### Response

Contains no body.

| Code            | Description                                                                   |
|-----------------|-------------------------------------------------------------------------------|
| 200 OK          | The word was successfully edited                                              |
| 400 Bad Request | The request wasn't parsed correctly or edition of the word was not successful |

- If no data is changed, no error is displayed and status code 200 is returned.

### `DELETE /dictionary/word/delete`

Deletes the word.

#### Request

| Field | Type   | Required | Description |
|-------|--------|----------|-------------|
| `id`  | uint64 | ✅      | Word ID     |

#### Response

Contains no body.

| Code            | Description                                                                    |
|-----------------|--------------------------------------------------------------------------------|
| 200 OK          | The word was successfully deleted                                              |
| 400 Bad Request | The request wasn't parsed correctly or deletion of the word was not successful |

- If there is no word with provided ID, then nothing is done and status code 200 is returned.

### `GET /dictionary/list`

Displays a page of words on dictionary webpage.

#### Request

Request does not contain body, but has the following query parameters:

| Query parameter | Type   | Required | Description                                 |
|-----------------|--------|----------|---------------------------------------------|
| page            | uint64 | ✅      | Number of page, positive number             |
| size            | uint64 | ✅      | Page size, a positive number. Default is 8  |

#### Response

<table>
    <tr>
        <td colspan="2">Field</td>
        <td>Type</td>
        <td>Description</td>
    </tr>
    <tr>
        <td colspan="2"></td>
        <td>array</td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td>`id`</td>
        <td>uint64</td>
        <td>ID of word</td>
    </tr>
    <tr>
        <td></td>
        <td>`article`</td>
        <td>string</td>
        <td>Article for a word</td>
    </tr>
    <tr>
        <td></td>
        <td>`word`</td>
        <td>string</td>
        <td>The word itself</td>
    </tr>
    <tr>
        <td></td>
        <td>`translation`</td>
        <td>string</td>
        <td>Translation for the word</td>
    </tr>
</table>

| Code            | Description                         |
|-----------------|-------------------------------------|
| 200 OK          | A page was formed and sent back     |
| 400 Bad Request | The request wasn't parsed correctly |

- If there are less words than requested, then maximum possible number of words will be returned. For example, if there are only 14 words and we ask for the second page of 8 words, then we will get only 6 words.
- If is expected that number of page in the request is at least 1.

### `GET /dictionary/getRandom`

Gets a random subset of shuffled words for training mode.

#### Request

Empty body.

#### Response

<table>
    <tr>
        <td colspan="2">Field</td>
        <td>Type</td>
        <td>Description</td>
    </tr>
    <tr>
        <td colspan="2"></td>
        <td>array</td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td>`id`</td>
        <td>uint64</td>
        <td>ID of word</td>
    </tr>
    <tr>
        <td></td>
        <td>`article`</td>
        <td>string</td>
        <td>Article for a word</td>
    </tr>
    <tr>
        <td></td>
        <td>`word`</td>
        <td>string</td>
        <td>The word itself</td>
    </tr>
    <tr>
        <td></td>
        <td>`translation`</td>
        <td>string</td>
        <td>Translation for the word</td>
    </tr>
</table>

| Code            | Description                                                                 |
|-----------------|-----------------------------------------------------------------------------|
| 200 OK          | A batch was retrieved formed and sent back                                  |
| 400 Bad Request | The request wasn't parsed correctly or words weren't retrieved successfully |

- Default random batch size is 10. It can be set in `.env` file with `WORD_RANDOM_BATCH_SIZE` variable.

### `POST /dictionary/upload`

Used to upload a csv file with dictionary.

#### Request

A csv file with the following structure: `article,word,translation`.

#### Response

Empty body.

| Code            | Description                                                      |
|-----------------|------------------------------------------------------------------|
| 200 OK          | File was processed, parsed and all words were added successfully |
| 400 Bad Request | There was an error with parsing with file                        |

- Option to upload not a `.csv` file is forbidden.