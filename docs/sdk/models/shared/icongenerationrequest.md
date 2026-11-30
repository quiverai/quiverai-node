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
        base64:
          "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
      },
    ],
  },
  subjects: [
    {
      image: {
        base64:
          "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
      },
      text: "<value>",
    },
  ],
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       | Example                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `attributes`                                                                                                      | [shared.SvgAttributes](../../../sdk/models/shared/svgattributes.md)                                               | :heavy_minus_sign:                                                                                                | Optional SVG root attributes requested by the caller.                                                             |                                                                                                                   |
| `autoCrop`                                                                                                        | *boolean*                                                                                                         | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |                                                                                                                   |
| `model`                                                                                                           | *string*                                                                                                          | :heavy_check_mark:                                                                                                | N/A                                                                                                               |                                                                                                                   |
| `prompt`                                                                                                          | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |                                                                                                                   |
| `reasoningEffort`                                                                                                 | [shared.IconGenerationRequestReasoningEffort](../../../sdk/models/shared/icongenerationrequestreasoningeffort.md) | :heavy_minus_sign:                                                                                                | Reasoning effort applied to this generation. When omitted, Arrow uses its default.                                | medium                                                                                                            |
| `sRef`                                                                                                            | *string*                                                                                                          | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |                                                                                                                   |
| `settings`                                                                                                        | [shared.IconGenerationRequestSettings](../../../sdk/models/shared/icongenerationrequestsettings.md)               | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |                                                                                                                   |
| `stream`                                                                                                          | *boolean*                                                                                                         | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |                                                                                                                   |
| `style`                                                                                                           | [shared.IconStyleContract](../../../sdk/models/shared/iconstylecontract.md)                                       | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |                                                                                                                   |
| `subjects`                                                                                                        | [shared.IconGenerationSubject](../../../sdk/models/shared/icongenerationsubject.md)[]                             | :heavy_check_mark:                                                                                                | N/A                                                                                                               |                                                                                                                   |