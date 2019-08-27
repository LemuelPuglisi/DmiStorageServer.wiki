## Files APIs

> **Name:** files.store 
>
> **Request:** localhost:8000/api/files
>
> **Method:** POST
>
> **Params:** name, author, folder_id, file (the file you want to store)
>
> **Response example:** 

```json
{
    "message": "File successfully uploaded"
}
```
*****
 

> **Name:** files.index
>
> **Request:** localhost:8000/api/files
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:** 

```json
[
    {
        "id": 6,
        "uid": "integrali5d5f0b126f854",
        "name": "integrali",
        "author": "Marco Rossi",
        "extension": "jpeg",
        "influence": 0,
        "user_id": 1,
        "folder_id": 1,
        "created_at": "2019-08-22 21:37:22",
        "updated_at": "2019-08-22 21:37:22"
    }
]
```
*****

> **Name:** files.show
>
> **Request:** localhost:8000/api/files/{id}
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:** 

```json
{
    "id": 6,
    "uid": "integrali5d5f0b126f854",
    "name": "integrali",
    "author": "Marco Rossi",
    "extension": "jpeg",
    "influence": 0,
    "user_id": 1,
    "folder_id": 1,
    "created_at": "2019-08-22 21:37:22",
    "updated_at": "2019-08-22 21:37:22"
}
```
*****


> **Name:** files.update
>
> **Request:** localhost:8000/api/files/{id} 
>
> **Method:** PUT|PATCH 
>
> **Params:** name, author, folder_id (Not all required, but at least 1)
>
> **Response example:** 

```json
{
    "message": "File successfully updated"
}
```
*****


> **Name:** files.destroy
>
> **Request:** localhost:8000/api/files/{id}
>
> **Method:** DELETE 
>
> **Params:** none
>
> **Response example:** 

```json
{
    "message": "File successfully deleted"
}
```
*****


> **Name:** files.extension
>
> **Request:** localhost:8000/api/files/{ext}/ext 
>
> **Method:** GET
>
> **Params:** none
>
> **Note:** This will return all the files with {ext} extension
>
> **Response example:** {png}

```json
[
    {
        "id": 3,
        "uid": "Limiti5d5e93bb90106",
        "name": "Limiti",
        "author": "Marco Rossi",
        "extension": "png",
        "influence": 1,
        "user_id": 1,
        "folder_id": 1,
        "created_at": "2019-08-22 13:08:11",
        "updated_at": "2019-08-22 18:54:01"
    }
]
```
*****
 

> **Name:** files.folder
>
> **Request:** localhost:8000/api/files/{id}/folder 
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:**

```json
{
    "content": {
        "id": 1,
        "display_name": "Derivate",
        "storage_name": "Derivate",
        "influence": 0,
        "subfolder_of": null,
        "course_id": 2,
        "created_at": "2019-08-22 12:05:10",
        "updated_at": "2019-08-22 12:05:10"
    },
    "error": null
}
```
*****
 

> **Name:** files.download
>
> **Request:** localhost:8000/api/files/{id}/download
>
> **Method:** GET
>
> **Params:** none
>
> **Response:** Forces the user's browser to download the file.

*****

> **Name:** files.stream
>
> **Request:** localhost:8000/api/files/{id}/stream
>
> **Method:** GET
>
> **Params:** none
>
> **Response:**  Display a file directly in the user's browser instead of initiating a download.
