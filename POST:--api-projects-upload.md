# API Documentation

### `POST: /api/projects/upload`
Upload zip file(s) to the server. The uploaded file(s) must fulfil the following criteria:

- File size is less than 100MB
- Each FASTA sequence is less than 20MB (Multiple FASTA sequences can be in the same file separated by header [header content followed by a less than (>) sign])
- Valid zip file (ie. having the mime types: `application/octet-stream` or `application/zip`)
- The header must contain `multipart/form-data`, otherwise, the file will not be uploaded

#### _Parameters:_ none

#### _Status Codes:_
- `200` : All of the or some of the files are uploaded
- `400` : No file is provided (bad request)
- `403` : Not logged in

#### _Output:_
- `files[].name` : (`String`) Name of the file (same name that is provided during upload)
- `files[].id` : (`String`) File ID, essential to differentiate each file of the uploaded zip files
- `files[].seq_type`: (`String`) Either `protein` or `nucleotide`, the possible seqeunce type
- `files[].status.code` : (`Integer`) Status code of the uploaded file(s)
- `files[].status.message` : (`String`) Status message (don't rely on this, it might be changed occasionally)

  | `files[].status.code` | `files[].status.message` |
  | --------------------- | ------------------------ |
  |           0           | Success!                 |
  |           1           | File size limit exceeded!|
  |           2           | Invalid mime type!       |
  |           3           | Invalid file!            |
  |           4           | File upload failed!      |

- `files[].data[]` : (`Array`) Contains the FASTA sequence headers and IDs
    - `data[].header` : (`String`) Header of the FASTA sequence, it is the actual data which is followed by the `>` in the FASTA files: it is essential that each FASTA sequence has some unique content in the header section, otherwise the sequences will be indistinguishable
    - `data[].id` : (`Integer`) Unique ID of each of the FASTA sequence

*NOTE: Any uploaded files older than 7 days will be deleted from the server without any warning.*

> All the data of the response is to be stored as they are necessary during the creation of the new projects.