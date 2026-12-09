# IconEditResponse

## Example Usage

```typescript
import { IconEditResponse } from "@quiverai/sdk/sdk/models/shared";

let value: IconEditResponse = {
  created: 540193,
  id: "<id>",
  svg: "<value>",
};
```

## Fields

| Field                                                                                                   | Type                                                                                                    | Required                                                                                                | Description                                                                                             |
| ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| `changed`                                                                                               | *boolean*                                                                                               | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `created`                                                                                               | *number*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `credits`                                                                                               | *number*                                                                                                | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `id`                                                                                                    | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `reasoningEffort`                                                                                       | [shared.IconEditResponseReasoningEffort](../../../sdk/models/shared/iconeditresponsereasoningeffort.md) | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `sRef`                                                                                                  | *string*                                                                                                | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `serviceTier`                                                                                           | [shared.IconEditResponseServiceTier](../../../sdk/models/shared/iconeditresponseservicetier.md)         | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `svg`                                                                                                   | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `usage`                                                                                                 | [shared.IconEditResponseUsage](../../../sdk/models/shared/iconeditresponseusage.md)                     | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |