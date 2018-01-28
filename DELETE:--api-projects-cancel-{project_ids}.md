# API Documentation

### `DELETE: /api/projects/cancel/{project_ids}`

Cancel the projects by project IDs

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
|          412           | Not a pending project.    |

*If a project is already cancelled, a status code of `200` will be returned.*