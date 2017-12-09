# API Documentation

### `GET: /api/projects/details/{project_id}`
Get the details of a project

#### _Parameters:_
- `project_id` : The project ID which details is requested

#### _Status Codes:_
- `200` : Success
- `400` : Invalid request
- `403` : Not logged in
- `422` : Invalid project ID

#### _Output:_
- `project.config` : (`Object`) See the `JSON format` section of the [`PUT: /api/projects/new`](./PUT:--api-projects-new)
- `project.editable` : (`Boolean`) Whether the project is editable or not
- `project.pending` : (`Boolean`) Whether the project is in the pending list or not
- `project.distance_matrix` : (`Array`|`null`) In order to make things easier, distance matrix is pre-formatted with species names in the first row and first column. 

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
- `project.sorted_species_relations` : (`Object`|`null`) Sorted species relation has the following format:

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
- `project.UPGMA_tree` : (`Array`|`null`) UPGMA tree: A hierarchy which can be represented as tree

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
- `project.NJ_tree` : (`Array`|`null`) Neighbor joining tree: A hierarchy which can be represented as tree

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

*NOTE: The last 4 (four) objects is set to `null` if the project is pending.*
> If a project is pending, use [`GET: /api/projects/status/{project_ids}`](./GET:--api-projects-status-%7Bproject_ids%7D) to get the current status of the project.
