# IconGenerationDocument

## Example Usage

```typescript
import { IconGenerationDocument } from "@quiverai/sdk/sdk/models/shared";

let value: IconGenerationDocument = {
  artworkId: "<id>",
  subject: "<value>",
  svg: "<value>",
};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `artworkId`                                           | *string*                                              | :heavy_check_mark:                                    | N/A                                                   |
| `mimeType`                                            | *string*                                              | :heavy_minus_sign:                                    | N/A                                                   |
| `status`                                              | [shared.Status](../../../sdk/models/shared/status.md) | :heavy_minus_sign:                                    | N/A                                                   |
| `subject`                                             | *string*                                              | :heavy_check_mark:                                    | N/A                                                   |
| `svg`                                                 | *string*                                              | :heavy_check_mark:                                    | N/A                                                   |