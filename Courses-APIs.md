## Course APIs


> **Name:** courses.index
>
> **Request:** localhost:8000/api/courses
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:**

```json
[
    {
        "id": 1,
        "name": "Algoritmi",
        "year": 2,
        "cfu": 9,
        "created_at": "2019-08-20 18:42:26",
        "updated_at": "2019-08-20 18:42:26"
    }
]
```
*****


> **Name:** courses.show
>
> **Request:** localhost:8000/api/courses/{id}
>
> **Method:** GET
>
> **Params:** none
>
> **Response example:**

```json
{
    "id": 1,
    "name": "Programmazione I",
    "year": 1,
    "cfu": 9,
    "created_at": "2019-08-20 18:42:26",
    "updated_at": "2019-08-20 18:42:26"
}
```
*****


> **Name:** courses.store
>
> **Request:** localhost:8000/api/courses
>
> **Method:** POST
>
> **Params:** name, year, cfu
>
> **Response example:**

```json
Without errors
{
    "message": "Course created successfully",
    "errors": null
}

With errors
{
    "message": "Course not created successfully",
    "errors": {
        "cfu": [
            "The cfu field is required."
        ]
    }
}

```
*****


> **Name:** courses.update
>
> **Request:** localhost:8000/api/courses/{id}
>
> **Method:** PUT|PATCH
>
> **Params:** name, year, cfu (Not all required)
>
> **Response example:**

```json
{
    "message": "Course updated successfully",
    "error": null
}
```
*****


> **Name:** courses.destroy
>
> **Request:** localhost:8000/api/courses/{id}
>
> **Method:** DELETE
>
> **Params:** none
>
> **Response example:**

```json
{
    "message": "Course successfully deleted"
}
```
*****


> **Name:** courses.sort
>
> **Request:** localhost:8000/api/courses/sort/{param}/{order}
>
> **Method:** GET
>
> **Params:** none
>
> **Notes**: {Param} must be choosed from {id, year, cfu, created_at, updated_at}, {order} could be 'asc' for ascendent or 'desc' for descendent. 
>
> **Response example:** Ordering by Id, descendent

```json
{
    "content": [
        {
            "id": 3,
            "name": "Algoritmi",
            "year": 2,
            "cfu": 9,
            "created_at": "2019-08-21 22:16:39",
            "updated_at": "2019-08-21 22:16:39"
        },
        {
            "id": 2,
            "name": "Programmazione II",
            "year": 1,
            "cfu": 9,
            "created_at": "2019-08-20 20:16:11",
            "updated_at": "2019-08-20 20:45:14"
        }
    ],
    "error": null
}
```
*****


> **Name:** courses.folders
>
> **Request:** localhost:8000/api/courses/{id}/folders
>
> **Method:** GET
>
> **Params:** root
>
> **Notes:** If root = true, then it will display only root folders.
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
            "subfolder_of": null,
            "course_id": 1,
            "created_at": "2019-08-21 20:22:51",
            "updated_at": "2019-08-21 21:21:10"
        },
        {
            "id": 7,
            "display_name": "Template",
            "storage_name": "Template",
            "influence": 0,
            "subfolder_of": null,
            "course_id": 1,
            "created_at": "2019-08-21 21:07:57",
            "updated_at": "2019-08-21 21:07:57"
        }
    ],
    "error": null
}
```
*****


> **Name:** courses.folders.sort 
>
> **Request:** localhost:8000/api/courses/{id}/folders/sort/{param}/{order}
>
> **Method:** GET
>
> **Params:** root
>
> **Notes**: {Param} must be choosed from {id, influence, created_at, updated_at}, {order} could be 'asc' for ascendent or 'desc' for descendent. If root = true, then it will display only root folders.
>
> **Response example:** Ordering by Id, descendent, root only folders

```json
{
    "content": [
        {
            "id": 7,
            "display_name": "Template",
            "storage_name": "Template",
            "influence": 0,
            "subfolder_of": null,
            "course_id": 1,
            "created_at": "2019-08-21 21:07:57",
            "updated_at": "2019-08-21 21:07:57"
        },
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
    ],
    "error": null
}
```
*****


> **Name:** courses.trend 
>
> **Request:** localhost:8000/api/courses/{id}/trend/{limit}
>
> **Method:** GET
>
> **Params:** none
>
> **Notes**: It will return the top {limit} files (by influence) from a course 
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