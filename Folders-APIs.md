## Folder APIs

> **Name:** folders.index
>
> **Request:** localhost:8000/api/folders
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:**

```json
[
    {
        "id": 4,
        "display_name": "Ereditarietà",
        "storage_name": "Ereditarietà",
        "influence": 0,
        "subfolder_of": null,
        "course_id": 1,
        "created_at": "2019-08-21 20:22:51",
        "updated_at": "2019-08-21 21:21:10"
    }
]
```
*****


> **Name:** folders.show
>
> **Request:** localhost:8000/api/folders/{id}
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:**

```json
{
    "id": 4,
    "display_name": "Ereditarietà",
    "storage_name": "Ereditarietà",
    "influence": 0,
    "subfolder_of": null,
    "course_id": 1,
    "created_at": "2019-08-21 20:22:51",
    "updated_at": "2019-08-21 21:21:10"
}
```
*****


> **Name:** folders.store
>
> **Request:** localhost:8000/api/folders
>
> **Method:** POST
>
> **Params:** display_name, course_id
>
> **Response example:**

```json
without errors
{
    "message": "Folder successfully created"
}
with errors
{
    "message": {
        "display_name": [
            "The display name has already been taken."
        ]
    }
}
```
*****


> **Name:** folders.update
>
> **Request:** localhost:8000/api/folders/{id}
>
> **Method:** PUT|PATCH
>
> **Params:** display_name, course_id
>
> **Response example:**

```json
{
    "message": "Folder updated successfully"
}
```
*****


> **Name:** folders.destroy
>
> **Request:** localhost:8000/api/folders/{id}
>
> **Method:** DELETE
>
> **Params:** none
>
> **Response example:**

```json
{
    "message": "Folder deleted successfully"
}
```
*****


> **Name:** folders.course
>
> **Request:** localhost:8000/api/folders/{id}/course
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
        "name": "Programmazione 1",
        "year": 1,
        "cfu": 9,
        "created_at": "2019-08-20 18:42:26",
        "updated_at": "2019-08-21 22:20:29"
    },
    "error": null
}
```
*****


> **Name:** folders.parent
>
> **Request:** localhost:8000/api/folders/{id}/parent
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:**

```json
{
    "content": {
        "id": 7,
        "display_name": "Template",
        "storage_name": "Template",
        "influence": 0,
        "subfolder_of": null,
        "course_id": 1,
        "created_at": "2019-08-21 21:07:57",
        "updated_at": "2019-08-21 21:07:57"
    },
    "error": null
}
```
*****


> **Name:** folders.subfolders
>
> **Request:** localhost:8000/api/folders/{id}/subfolders
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:**

```json
{
    "content": [
        {
            "id": 4,
            "display_name": "Ereditarietà",
            "storage_name": "Ereditarietà",
            "influence": 0,
            "subfolder_of": 7,
            "course_id": 1,
            "created_at": "2019-08-21 20:22:51",
            "updated_at": "2019-08-21 22:50:09"
        }
    ],
    "error": null
}
```
*****


> **Name:** folders.files
>
> **Request:** localhost:8000/api/folders/{id}/files
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:** 

```json
{
    "content": [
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
        },
        {
            "id": 5,
            "uid": "Teoremi5d5e9f943d2a1",
            "name": "Teoremi",
            "author": "Giuseppe Verdi",
            "extension": "jpg",
            "influence": 0,
            "user_id": 1,
            "folder_id": 1,
            "created_at": "2019-08-22 13:58:44",
            "updated_at": "2019-08-22 14:04:41"
        }
    ],
    "error": null
}
```
*****



> **Name:** folders.files.extension
>
> **Request:** localhost:8000/api/folders/{id}/files/{ext}/ext
>
> **Method:** GET
>
> **Params:** none
>
> **Note:** This will return all the files with {ext} extension from the selected folder
>
> **Response example:** {png}

```json
{
    "content": [
        {
            "id": 3,
            "uid": "Limiti5d5e93bb90106",
            "name": "Limiti",
            "author": "Di Fazio",
            "extension": "png",
            "influence": 1,
            "user_id": 1,
            "folder_id": 1,
            "created_at": "2019-08-22 13:08:11",
            "updated_at": "2019-08-22 18:54:01"
        }
    ],
    "error": null
}
```
*****


> **Name:** folders.files.sort
>
> **Request:** localhost:8000/api/folders/{id}/files/sort/{param}/{order}
>
> **Method:** GET
>
> **Params:** none
>
> **Note:** This will return all the files ordered by a {param} in an {order}
>
> **Response example:** {order by influence, descendant}

```json
{
    "content": [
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
        },
        {
            "id": 5,
            "uid": "Teoremi5d5e9f943d2a1",
            "name": "Teoremi",
            "author": "Giuseppe Verdi",
            "extension": "jpg",
            "influence": 0,
            "user_id": 1,
            "folder_id": 1,
            "created_at": "2019-08-22 13:58:44",
            "updated_at": "2019-08-22 14:04:41"
        }
    ],
    "error": null
}
```
*****