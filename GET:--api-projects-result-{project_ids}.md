# API Documentation

### `GET: /api/projects/result/{project_ids}`

Download the results for the supplied project IDs

#### _Parameters:_
- `project_ids` : A comma separated list of project IDs

#### _Status Codes:_
- `200` : The request was successful and a file named `projects.zip` is supplied
- `400` : No project id is provided
- `403` : Access forbidden (if not logged in)
- `422` : One or more project IDs do not exists or weren't successfully executed
- `500` : Failed to get results for some unknown reason

#### _Output:_
`projects.zip` is supplied on success (`200`), otherwise a JSON file with `status` is returned.
The `projects.zip` file contains a zip file for each of the projects, ie. if `24` be a project ID, the corresponding result file will be `project_24.zip`. Each of the project file contains `SpeciesRelation.txt`, `DistanceMatrix.txt`, `Neighbour tree.jpg`, `UPGMA tree.jpg` and `config.json`.
> The file `config.json` has the standard format and can be imported easily.