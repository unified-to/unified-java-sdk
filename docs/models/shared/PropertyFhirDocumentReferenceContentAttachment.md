# PropertyFhirDocumentReferenceContentAttachment

Where to access the document


## Fields

| Field                                                        | Type                                                         | Required                                                     | Description                                                  |
| ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| `contentType`                                                | *Optional\<String>*                                          | :heavy_minus_sign:                                           | Mime type of the content, with charset etc.                  |
| `creation`                                                   | *Optional\<String>*                                          | :heavy_minus_sign:                                           | Date attachment was first created                            |
| `data`                                                       | *Optional\<String>*                                          | :heavy_minus_sign:                                           | Data inline, base64ed                                        |
| `extension`                                                  | List\<[FhirExtension](../../models/shared/FhirExtension.md)> | :heavy_minus_sign:                                           | data-absent-reason when nothing is known about the content   |
| `title`                                                      | *Optional\<String>*                                          | :heavy_minus_sign:                                           | Label to display in place of the data                        |
| `url`                                                        | *Optional\<String>*                                          | :heavy_minus_sign:                                           | Uri where the data can be found                              |