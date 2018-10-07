# API Documentation

### `GET: /api/projects/details/{project_id}`
Get the details of a project

#### _Parameters:_
- `project_id` : The project ID whose details is requested

#### _Status Codes:_
- `200` : Success
- `400` : Invalid request
- `403` : Not logged in
- `422` : Invalid project ID

#### _Output:_
- `project.config` : (`Object`|`null`) See the `JSON format` section of the [`PUT: /api/projects/new`](./PUT:--api-projects-new)
- `project.meta_data` : (`Object`) Contains project meta data
	- `meta_data.date_created` : (`String`) Data time in GMT (format: `YYYY-MM-DD HH:II:SS`)
	- `meta_data.exec_duration` : (`Integer`) Execution time in seconds
    - `meta_data.success` : (`Boolean`) Whether the project execution was successful
    - `meta_data.editable` : (`Boolean`) Whether the project is editable
    - `meta_data.pending` : (`Boolean`) Whether the project is pending
    - `meta_data.cancelled` : (`Boolean`) Whether the project is cancelled
    - `meta_data.failed` : (`Boolean`) Whether the project is failed
- `project.result`: (`Object`|`null`) Contains the results prior to execution
    - `result.distance_matrix` : (`Array`|`null`) In order to make things easier, the distance matrix is pre-formatted with species names in the first row and first column. 

        ```json
        [
            [null, "Homo sapiens", "Escherichia coli"],
            ["Homo sapiens", null, 0.0432],
            ["Escherichia coli", null, null]
        ]
        ```
        Can be interpreted as:
        
        <table>
        <caption>Table: Dissimilarity Index</caption>
        <thead>
            <tr>
                <td>(null)</td>
                <th>Homo sapiens</th>
                <th>Escherichia coli</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <th>Homo sapiens</th>
                <td>(null)</td>
                <td>0.0432</td>
            </tr>
            <tr>
                <th>Escherichia coli</th>
                <td>(null)</td>
                <td>(null)</td>
            </tr>
        </tbody>
        </table>
    - `result.sorted_species_relations` : (`Object`|`null`) Sorted species relation has the following format:

        ```json
        {
            "Homo sapiens": ["Homo sapiens", "Escherichia coli"],
            "Escherichia coli" : ["Escherichia coli", "Homo sapiens"]
        }
        ```
        can be interpreted as:
        
        <table>
        <caption>Table: Sorted Species Relations</caption>
        <thead>
            <tr>
                <th>Species</th>
                <th colspan=3>Relations</th>
            </tr>
        </thead>
        <tbody>
            <tr>
                <th>Homo sapiens</th>
                <td>Homo sapiens</td>
                <td>&rarr;</td>
                <td>Escherichia coli</td>
            </tr>
            <tr>
                <th>Escherichia coli</th>
                <td>Escherichia coli</td>
                <td>&rarr;</td>
                <td>Homo sapiens</td>
            </tr>
        </tbody>
        </table>
    - `result.UPGMA_tree` : (`Array`|`null`) UPGMA tree: A hierarchy which can be represented as tree

        ```json
        [
            ["silkworm", "ant"],
            [
                [
                    ["wolf", "leopard"],
                    "alligator"
                ],
                "tiger"
            ]
        ]
        ```
        can be represented as:
        
        ```
                  silkworm
              _ /
          _ /   \
            \     ant    tiger
             \ _ _ _ _ /         alligator
                       \ _ _ _ /           wolf
                               \ _ _ _ _ /
                                         \ 
                                           leopard
        ```
    - `result.NJ_tree` : (`Array`|`null`) Neighbor joining tree: A hierarchy which can be represented as tree

        ```json
        [
            [
                [
                    [
                        ["silkworm", "ant"],
                        "alligator"
                    ],
                    "leopard"
                ],
                "wolf"
            ],
            "tiger"
        ]
        ```
        which can be represented as:
        
        ```
            tiger
        _ /         wolf
          \ _ _ _ /       leopard
                  \ _ _ /           alligator
                        \ _ _ _ _ /             ant
                                  \ _ _ _ _ _ /
                                              \
                                                silkworm
        ```

*NOTE: The `project.result` is set to `null` if the project is not successful. Also, `project.config` is set to `null` if the project is cancelled and isn't reversible.*
> If a project is pending, use [`GET: /api/projects/status/{project_ids}`](./GET:--api-projects-status-%7Bproject_ids%7D) to get the current status of the project.
