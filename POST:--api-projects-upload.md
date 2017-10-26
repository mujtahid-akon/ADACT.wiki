# API Documentation

### `POST: /api/projects/upload`

Upload zip file(s) to the server. The uploaded file(s) must fulfill the following criteria:
- Zip file size is less than 100MB
- Each FASTA sequence is less than 20MB (Multiple FASTA sequence can be in the same file separated by header [`>` followed by header content])
- A valid zip file (ie. having the mime types: `application/octet-stream` or `application/zip`)
- The header must contain `multipart/form-data`, otherwise file will not be uploaded

#### _Parameters:_ none

#### _Status Codes:_
- `200` : All of the or some of the files are uploaded
- `400` : No file is provided
- `403` : Not logged in

#### _Output:_
- `files[].name` : Name of the file (same name that is provided during upload)
- `files[].id` : File ID, essential to differentiate each file of the uploaded zip files
- `files[].status.code` : Status code of the uploaded file(s)
- `files[].status.message` : Status message (don't rely on this, it might be changed occasionally)

  | `files[].status.code` | `files[].status.message` |
  | --------------------- | ------------------------ |
  |           0           | Success!                 |
  |           1           | File size limit exceeded!|
  |           2           | Invalid mime type!       |
  |           3           | Invalid file!            |
  |           4           | File upload failed!      |
- `files[].data[]` : Array containing the FASTA sequence headers and IDs
    - `data[].header` : Header of the FASTA sequence, it is the actually data which is followed by the `>` in the FASTA files: it is essential that each FASTA sequence has some unique content in the header section, otherwise the sequences will be indistinguishable
    - `data[].id` : Unique ID of each of the FASTA sequence

*NOTE: The user must store all of the data of the response as they are necessary during the creation of new projects.*

