# Mudbase::FileUploadResponse

## Properties

| Name | Type | Description | Notes |
| ---- | ---- | ----------- | ----- |
| **success** | **Boolean** | Whether the upload succeeded. | [optional] |
| **message** | **String** |  | [optional] |
| **file** | [**FileMetadata**](FileMetadata.md) |  | [optional] |
| **files** | [**Array&lt;FileMetadata&gt;**](FileMetadata.md) | Uploaded file metadata array. The server returns an array even for a single-file upload. Populate from the server files field; fall back to [file] when files is absent. | [optional] |

## Example

```ruby
require 'mudbase'

instance = Mudbase::FileUploadResponse.new(
  success: null,
  message: null,
  file: null,
  files: null
)
```

