# API Documentation

### `PUT: /api/projects/new`
Create new projects

- The request will be in JSON format as described below and can be either text or file contents (but NOT a file)
- Multiple projects can be created at the same time (which are to be in a JSON text)
- Only 5 (five) projects are allowed per request. If the JSON text contains more than 5 projects, only 5 projects will be created and others will simply be ignored

#### _JSON format:_
The format of a single project (ie. JSON object) is like the following: (possible values are inside the square bracket, separated by a pipe sign)

- `project_name` : (`String`) Name of the project
- `aw_type` : (`String`) [`maw`|`raw`] Absent word type. `maw` stands for Minimal Absent Words and `raw` stands for Relative Absent Words
- `kmer` : (`Object`) KMer object containing maximum and minimum values
    - `kmer.min` : (`Integer`)
    - `kmer.max` : (`Integer`)
- `inversion` : (`Boolean`) Whether to use reverse complement or not
- `dissimilarity_index` : (`String`) Dissimilarity index for either `maw` or `raw` based on the `aw_type` parameter. See the table below for a list of possible values
- `sequence_type` : (`String`) [`nucleotide`|`protein`] DNA/RNA sequence type. In the web site there's a mechanism to detect this automatically for the given GIN/ACCN numbers. *Sequence type isn't checked on the server side!*
- `type` : (`String`) [`file`|`accn_gin`] Whether you are providing uploaded files or just the ACCN/GIN
- `file_id` : (`String`) The file id that is received from the [`POST: /api/projects/upload`](./POST:--api-projects-upload), optional for the `type` `accn_gin` and required for the `type` `file`
- `data[]` : (`Array`) Sequence data
    - `data[].id` : (`Integer`|`String`) ACCN/GIN number for `type` `accn_gin` and the unique ID (ie. `data[].id`) got from the [`POST: /api/projects/upload`](./POST:--api-projects-upload) request for the `type` `file`
    - `data[].id_type` : (`String`) [`protein`|`nucleotide`|`file`] What kind of ID is provided, this can be detected using the NCBI's website (or API)
    - `data[].title` : (`String`) Title/Header, it's not mandatory to respect the default header for `type` file where the header is got from the server side. Custom header/title can be used
    - `data[].type` : (`String`) [`gin`|`accn`|`file`] Whether the supplied sequence is ACCN/GIN or file
    - `data[].gin` : (`Integer`|`NULL`) GIN number for the given ACCN/GIN, use `NULL` for the `type` `file`.
    - `data[].short_name` : (`String`) Short name for the given sequence, the length can be up to 15 characters

<table id="dissimilarity_index">
<caption>Table: Dissimilarity Index short forms and their meanings</caption>
<thead>
    <tr>
        <th><code>dissimilarity_index</code></th>
        <th>Meaning</th>
    </tr>
</thead>
<tbody>
    <tr>
        <th colspan=2 align=left>For Minimal Absent Words</th>
    </tr>
    <tr>
        <td><code>MAW_LWI_SDIFF</code></td>
        <td>Length weighted index of symmetric difference of MAW sets</td>
    </tr>
    <tr>
        <td><code>MAW_LWI_INTERSECT</code></td>
        <td>Length weighted index of intersection of MAW sets</td>
    </tr>
    <tr>
        <td><code>MAW_GCC_SDIFF</code></td>
        <td>GC content of symmetric difference of MAW sets</td>
    </tr>
    <tr>
        <td><code>MAW_GCC_INTERSECT</code></td>
        <td>GC content of intersection of MAW sets</td>
    </tr>
    <tr>
        <td><code>MAW_JD</code></td>
        <td>Jaccard Distance of MAW sets</td>
    </tr>
    <tr>
        <td><code>MAW_TVD</code></td>
        <td>Total Variation Distance of MAW sets</td>
    </tr>
    <tr>
        <th colspan=2 align=left>For Relative Absent Words</th>
    </tr>
    <tr>
        <td><code>RAW_LWI</code></td>
        <td>Length weighted index of RAW set</td>
    </tr>
    <tr>
        <td><code>RAW_GCC</code></td>
        <td>GC content of RAW set</td>
    </tr>
</tobdy>
</table>

The above JSON object *must* be inside a JSON array even if only a single project is requested to be created.

> For your own convenience, use unique names in each request to distinguish one project from the others. However, this does not imply that the project name is unique, ie. a user can have multiple projects with the same name.

#### _Parameters:_ none

#### _Status Codes:_
- `200` : Success
- `400` : Bad request
- `403` : Not logged in

#### _Output:_
- `projects[].name` : (`String`) Name of the project
- `projects[].id` : (`Integer`) Project ID
