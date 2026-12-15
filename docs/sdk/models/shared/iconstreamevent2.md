# IconStreamEvent2

## Example Usage

```typescript
import { IconStreamEvent2 } from "@quiverai/sdk/sdk/models/shared";

let value: IconStreamEvent2 = {
  data: {
    code: "operation_rate_limit_exceeded",
    message: "<value>",
    requestId: "<id>",
    status: 904062,
    type: "error",
  },
  event: "error",
};
```

## Fields

| Field                                                                                   | Type                                                                                    | Required                                                                                | Description                                                                             |
| --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `data`                                                                                  | [shared.PublicErrorSseEventData](../../../sdk/models/shared/publicerrorsseeventdata.md) | :heavy_check_mark:                                                                      | N/A                                                                                     |
| `event`                                                                                 | *"error"*                                                                               | :heavy_check_mark:                                                                      | N/A                                                                                     |