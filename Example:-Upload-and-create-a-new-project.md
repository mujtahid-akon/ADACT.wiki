# Example: Upload and create a new project

## Upload a file
URL with method: `POST`: `/api/projects/upload`

#### Headers
- `Cookie`: `PHPSESSID=xxxxyyyyzzzz` (Use real session id)
- `Content-Type`: `multipart/form-data`
- Others (file upload header, etc.)

#### Example Output:
```json
{
    "files": [
        {
            "name": "testfilelite.zip",
            "id": "2d8457c492e213068c0b43e9a3841f26be9d7df3e0e2cddb10f4fd2a4b1ad4ea0fa7592efbc8c21e2b8cf88e25f7a52774f85394f0e1c4632fa9a2443d851139",
            "data": [
                {
                    "header": "gi|568815580|ref|NC_000018.10| Homo sapiens chromosome 18, GRCh38.p7 Primary Assembly",
                    "id": 1538033508
                },
                {
                    "header": "NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome",
                    "id": 1538033509
                }
            ],
            "status": {
                "code": 0,
                "message": "Success!"
            }
        }
    ],
    "status": {
        "code": 200,
        "message": "Success."
    }
}
```

## Create a new project based on the files above
URL with method: `PUT`: `/api/projects/new`

#### Headers
- `Cookie`: `PHPSESSID=xxxxyyyyzzzz` (Use real session id)
- `Content-Type`: `application/json` (Optional)
- Other regular headers

#### Example Input: (based on the above file)
```json
[
	{
		"project_name": "API Test",
		"aw_type": "maw",
		"kmer": {
			"min": 5,
			"max": 8
		},
		"inversion": false,
		"dissimilarity_index": "MAW_JD",
		"sequence_type": "nucleotide",
		"type": "file",
		"file_id": "2d8457c492e213068c0b43e9a3841f26be9d7df3e0e2cddb10f4fd2a4b1ad4ea0fa7592efbc8c21e2b8cf88e25f7a52774f85394f0e1c4632fa9a2443d851139",
		"data": [
			{
				"id": "1538033508",
				"id_type": "file",
				"title": "gi|568815580|ref|NC_000018.10| Homo sapiens chromosome 18, GRCh38.p7 Primary Assembly",
				"type": "file",
				"gin": null,
				"short_name": "Human"
			},
			{
				"id": "1538033509",
				"id_type": "file",
				"title": "NC_000913.3 Escherichia coli str. K-12 substr. MG1655, complete genome",
				"type": "file",
				"gin": null,
				"short_name": "E_Coli"
			}
		]
	}
]
```

#### Example Output:
```json
{
    "projects": [
        {
            "name": "API Test",
            "id": 7
        }
    ],
    "status": {
        "code": 200,
        "message": "Success!"
    }
}
```
