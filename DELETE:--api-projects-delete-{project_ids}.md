# API Documentation

### `DELETE: /api/projects/delete/{project_ids}`

Delete the projects by project IDs

#### _Parameters:_
- `project_ids` : A comma separated list of project IDs

#### _Status Codes:_
- `200` : The request was successful
- `400` : No project ID is supplied
- `403` : Access forbidden (if not logged in)

#### _Output:_
- `projects[].id` : (`Integer`) Project ID
- `projects[].status.code` : (`Integer`) Status code
- `projects[].status.message` : (`String`) Status message (do not rely on this as this might be occasionally changed)

|`projects[].status.code`|`projects[].status.message`|
| ---------------------- | ------------------------- |
|          200           | Success!                  |
|          500           | Failed!                   |
|          404           | Project does not exist.   |