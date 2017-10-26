# API Documentation

### `GET: /api/projects/result/{project_ids}`

Download the results for the supplied project IDs

#### _Parameters:_
- `project_ids` : A comma separated list of project IDs

#### _Status Codes:_
- `200` : The request was successful and a file named `projects.zip` is supplied
- `400` : No project id is provided
- `403` : Access forbidden (if not logged in)
- `422` : One or more project IDs do not exists
- `500` : Failed to get results for some unknown reason

#### _Output:_
`projects.zip` returned on success (`200`), otherwise a JSON file is returned.
