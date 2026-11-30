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
| `created`                                                                                               | *number*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `credits`                                                                                               | *number*                                                                                                | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `id`                                                                                                    | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `reasoningEffort`                                                                                       | [shared.IconEditResponseReasoningEffort](../../../sdk/models/shared/iconeditresponsereasoningeffort.md) | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `sRef`                                                                                                  | *string*                                                                                                | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `serviceTier`                                                                                           | [shared.ServiceTier](../../../sdk/models/shared/servicetier.md)                                         | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |
| `svg`                                                                                                   | *string*                                                                                                | :heavy_check_mark:                                                                                      | N/A                                                                                                     |
| `usage`                                                                                                 | [shared.Usage](../../../sdk/models/shared/usage.md)                                                     | :heavy_minus_sign:                                                                                      | N/A                                                                                                     |