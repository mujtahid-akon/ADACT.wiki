# API Documentation

### `GET: /api/projects/{project_ids}`
Get metadata of all projects or of the requested project IDs

#### _Parameters:_
- `project_ids` : (*optional*) A comma separated list of project IDs (omitting this parameter returns the info of all the projects)

#### _Status Codes:_
- `200` : Success
- `403` : Not logged in

#### _Output:_
- `projects[].id` : (`Integer`) Project ID
- `projects[].name` : (`String`) Project name
- `projects[].date_created` : (`String`) Data time in GMT (format: `YYYY-MM-DD HH:II:SS`)
- `projects[].exec_duration` : (`Integer`) Execution time in seconds
- `projects[].editable` : (`Boolean`) Whether the project is editable
- `projects[].success` : (`Boolean`) Whether the project is successfully executed
- `projects[].failed` : (`Boolean`) Whether the project is failed
- `projects[].cancelled` : (`Boolean`) Whether the project is cancelled
- `projects[].pending` : (`Boolean`) Whether the project is a pending project or not (To get current status of a pending status, use [`GET: /api/projects/status/{project_ids}`](./GET:--api-projects-status-%7Bproject_ids%7D))

*NOTE: If `project_ids` is set, only the existing IDs will be returned and any non-existent ID will be ignored.*
> To get details of a project, use [`GET: /api/projects/details/{project_id}`](./GET:--api-projects-details-%7Bproject_id%7D)
