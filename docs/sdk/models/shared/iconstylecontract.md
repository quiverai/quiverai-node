# IconStyleContract

## Example Usage

```typescript
import { IconStyleContract } from "@quiverai/sdk/sdk/models/shared";

let value: IconStyleContract = {
  references: [
    {
      base64:
        "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
    },
  ],
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `attributes`                                                            | [shared.StyleAttributes](../../../sdk/models/shared/styleattributes.md) | :heavy_minus_sign:                                                      | N/A                                                                     |
| `prompt`                                                                | *string*                                                                | :heavy_minus_sign:                                                      | N/A                                                                     |
| `references`                                                            | *shared.ImageInputReference*[]                                          | :heavy_minus_sign:                                                      | N/A                                                                     |