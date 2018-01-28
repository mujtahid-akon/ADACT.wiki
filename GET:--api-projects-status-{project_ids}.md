# API Documentation

### `GET: /api/projects/status/{project_ids}`

Get status of the pending projects or requested project IDs

#### _Parameters:_
- `project_ids` : (*optional*) A comma separated list of project IDs

#### _Status Codes:_
- `200` : The request was successful
- `403` : Access forbidden (if not logged in)
- `404` : The request was successful, but there’s no pending projects (not applicable when `project_ids` is set).

#### _Output:_
- `projects[].id` : (`Integer`) Project ID
- `projects[].status.code` : (`Integer`) Status code
- `projects[].status.message` : (`String`) Status message (do not rely on this as this might be occasionally changed)

|`projects[].status.code`|   `projects[].status.message`   |
| ---------------------- | ------------------------------- |
|           0            | Success!                        |
|           1            | Failed!                         |
|           2            | Queued                          |
|           3            | Fetching FASTA files...         |
|           4            | Finding Absent Words...         |
|           5            | Generating Distance Matrix...   |
|           6            | Generating Phylogenetic Trees...|
|           7            | Generating final results...     |
|           8            | Project cancelled!              |
|          404           | Project does not exist!         |

> Unlike other outputs, status returns status for the non-existent project IDs too.
