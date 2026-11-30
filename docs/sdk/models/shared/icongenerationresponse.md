# IconGenerationResponse

## Example Usage

```typescript
import { IconGenerationResponse } from "@quiverai/sdk/sdk/models/shared";

let value: IconGenerationResponse = {
  created: 906339,
  data: [
    {
      artworkId: "<id>",
      subject: "<value>",
      svg: "<value>",
    },
  ],
  id: "<id>",
  sRef: "<value>",
  styleCreated: false,
};
```

## Fields

| Field                                                                                                               | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `created`                                                                                                           | *number*                                                                                                            | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `credits`                                                                                                           | *number*                                                                                                            | :heavy_minus_sign:                                                                                                  | N/A                                                                                                                 |
| `data`                                                                                                              | [shared.IconGenerationDocument](../../../sdk/models/shared/icongenerationdocument.md)[]                             | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `id`                                                                                                                | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `reasoningEffort`                                                                                                   | [shared.IconGenerationResponseReasoningEffort](../../../sdk/models/shared/icongenerationresponsereasoningeffort.md) | :heavy_minus_sign:                                                                                                  | N/A                                                                                                                 |
| `sRef`                                                                                                              | *string*                                                                                                            | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `serviceTier`                                                                                                       | [shared.IconGenerationResponseServiceTier](../../../sdk/models/shared/icongenerationresponseservicetier.md)         | :heavy_minus_sign:                                                                                                  | N/A                                                                                                                 |
| `styleCreated`                                                                                                      | *boolean*                                                                                                           | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `usage`                                                                                                             | [shared.IconGenerationResponseUsage](../../../sdk/models/shared/icongenerationresponseusage.md)                     | :heavy_minus_sign:                                                                                                  | N/A                                                                                                                 |