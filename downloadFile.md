This utility attempts to download the file content provided in a browser environment.

### Basic usage
```typescript
const content: FileContent = "base64string_or_binary";
downloadFile(content, 'file.pdf', FileType.PDF);
```

### Properties
| Param | Type | Description |
|------ | ---- | ----------- |
| content | FileContent | The content of the file to be downloaded |
| fileName | string | The name of the file to be downloaded |
| type | FileType | The type of the file to be downloaded |

### Types

#### FileContent
`FileContent` is a union type of `string` or `ArrayBuffer`

#### FileType
An `enum` of the supported file types that maps to a corresponding content type.
| Name | Content Type |
| ------ | ----------- |
| JSON | application/json |
| PDF | application/pdf |
| SpreadSheet | application/vnd.openxmlformats-officedocument.spreadsheetml.sheet |
| XML | text/xml |
| `null` | text/plain |