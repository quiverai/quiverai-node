# IconGenerationRequest

## Example Usage

```typescript
import { IconGenerationRequest } from "@quiverai/sdk/sdk/models/shared";

let value: IconGenerationRequest = {
  attributes: {
    viewBox: {
      height: 512,
      minX: 0,
      minY: 0,
      width: 512,
    },
  },
  model: "Grand Cherokee",
  reasoningEffort: "medium",
  style: {
    references: [
      {
        url: "https://example.com/uploads/reference1.png",
      },
    ],
  },
  subjects: [
    {
      image: {
        url: "https://example.com/uploads/reference1.png",
      },
      text: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                                                                               | Type                                                                                                                                | Required                                                                                                                            | Description                                                                                                                         | Example                                                                                                                             |
| ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| `allowStyles`                                                                                                                       | *boolean*                                                                                                                           | :heavy_minus_sign:                                                                                                                  | Set to `true` to allow this request to save a new reusable Style when your organization and project permit it. Defaults to `false`. |                                                                                                                                     |
| `attributes`                                                                                                                        | [shared.SvgAttributes](../../../sdk/models/shared/svgattributes.md)                                                                 | :heavy_minus_sign:                                                                                                                  | Optional SVG root attributes requested by the caller.                                                                               |                                                                                                                                     |
| `autoCrop`                                                                                                                          | *boolean*                                                                                                                           | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |                                                                                                                                     |
| `model`                                                                                                                             | *string*                                                                                                                            | :heavy_check_mark:                                                                                                                  | N/A                                                                                                                                 |                                                                                                                                     |
| `prompt`                                                                                                                            | *string*                                                                                                                            | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |                                                                                                                                     |
| `reasoningEffort`                                                                                                                   | [shared.IconGenerationRequestReasoningEffort](../../../sdk/models/shared/icongenerationrequestreasoningeffort.md)                   | :heavy_minus_sign:                                                                                                                  | Reasoning effort applied to this generation. When omitted, Arrow uses its default.                                                  | medium                                                                                                                              |
| `sRef`                                                                                                                              | *string*                                                                                                                            | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |                                                                                                                                     |
| `settings`                                                                                                                          | [shared.Settings](../../../sdk/models/shared/settings.md)                                                                           | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |                                                                                                                                     |
| `stream`                                                                                                                            | *boolean*                                                                                                                           | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |                                                                                                                                     |
| `style`                                                                                                                             | [shared.IconStyleContract](../../../sdk/models/shared/iconstylecontract.md)                                                         | :heavy_minus_sign:                                                                                                                  | N/A                                                                                                                                 |                                                                                                                                     |
| `subjects`                                                                                                                          | [shared.IconGenerationSubject](../../../sdk/models/shared/icongenerationsubject.md)[]                                               | :heavy_check_mark:                                                                                                                  | N/A                                                                                                                                 |                                                                                                                                     |