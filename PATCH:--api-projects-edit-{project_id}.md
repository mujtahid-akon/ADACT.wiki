# API Documentation

### `PATCH: /api/projects/edit/{project_id}`

Edit an editable project
- Only the last project that was successful can be edited (whether a project is editable can be checked using [`GET: /api/projects/{project_ids}`](./GET:--api-projects-%7Bproject_ids%7D))
- Only `aw_type`, `inversion`, `dissimilarity_index`, `kmer.min`, `kmer.max` can be edited
- Just like [`PUT: /api/projects/new`](./PUT:--api-projects-new), a json text or file contents (NOT a file) is to be supplied

#### _JSON Format:_
A json object should contain the following attributes: (For more info, see [`PUT: /api/projects/new`](./PUT:--api-projects-new#json-format))
- `aw_type` : (`String`) [`maw`|`raw`] Absent word type.
- `kmer` : (`Object`) KMer object containing maximum and minimum values
    - `kmer.min` : (`Integer`)
    - `kmer.max` : (`Integer`)
- `inversion` : (`Boolean`) Whether to use reverse complement or not
- `dissimilarity_index` : (`String`) Dissimilarity index for either `MAW` or `RAW` based on the `aw_type` parameter.

#### _Parameters:_
- `project_id` : The ID of the project to be edited

#### _Status Codes:_
- `200` : The request was successful
- `304` : No modification in the config file
- `400` : No project ID is supplied
- `403` : Access forbidden (if not logged in)
- `412` : Project is not editable
- `500` : Failed to edit the project

#### _Output:_ None

> The above method only sends the server a request to edit the (editable) project. Similar to a new project, it may take sometime to generate the result.