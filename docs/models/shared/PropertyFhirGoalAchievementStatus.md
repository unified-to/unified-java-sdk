# PropertyFhirGoalAchievementStatus

in-progress | improving | worsening | no-change | achieved | sustaining | not-achieved | no-progress | not-attainable (goal-achievement)


## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `coding`                                                              | List\<[FhirCoding](../../models/shared/FhirCoding.md)>                | :heavy_minus_sign:                                                    | Codes defined by a terminology system                                 |
| `extension`                                                           | List\<[FhirExtension](../../models/shared/FhirExtension.md)>          | :heavy_minus_sign:                                                    | Extensions, eg. data-absent-reason when a required concept is unknown |
| `text`                                                                | *Optional\<String>*                                                   | :heavy_minus_sign:                                                    | Plain text representation of the concept                              |