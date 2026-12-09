# IconStreamEvent

## Example Usage

```typescript
import { IconStreamEvent } from "@quiverai/sdk/sdk/models/shared";

let value: IconStreamEvent = {
  data: {},
  event: "error",
};
```

## Fields

| Field                                               | Type                                                | Required                                            | Description                                         |
| --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- | --------------------------------------------------- |
| `data`                                              | Record<string, *any*>                               | :heavy_check_mark:                                  | N/A                                                 |
| `event`                                             | [shared.Event](../../../sdk/models/shared/event.md) | :heavy_check_mark:                                  | N/A                                                 |