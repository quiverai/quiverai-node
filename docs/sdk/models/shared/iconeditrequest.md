# IconEditRequest

## Example Usage

```typescript
import { IconEditRequest } from "@quiverai/sdk/sdk/models/shared";

let value: IconEditRequest = {
  model: "Model S",
  prompt: "<value>",
  reasoningEffort: "medium",
  references: [
    {
      base64:
        "iVBORw0KGgoAAAANSUhEUgAAAAEAAAABCAYAAAAfFcSJAAAADUlEQVR42mNk+M9QDwADhgGAWjR9awAAAABJRU5ErkJggg==",
    },
  ],
  svgSource: {
    url: "https://example.com/uploads/source.svg",
  },
};
```

## Fields

| Field                                                                                                 | Type                                                                                                  | Required                                                                                              | Description                                                                                           | Example                                                                                               |
| ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `model`                                                                                               | *string*                                                                                              | :heavy_check_mark:                                                                                    | N/A                                                                                                   |                                                                                                       |
| `prompt`                                                                                              | *string*                                                                                              | :heavy_check_mark:                                                                                    | N/A                                                                                                   |                                                                                                       |
| `reasoningEffort`                                                                                     | [shared.IconEditRequestReasoningEffort](../../../sdk/models/shared/iconeditrequestreasoningeffort.md) | :heavy_minus_sign:                                                                                    | Reasoning effort applied to this edit. When omitted, Arrow uses its default.                          | medium                                                                                                |
| `references`                                                                                          | *shared.ImageInputReference*[]                                                                        | :heavy_minus_sign:                                                                                    | N/A                                                                                                   |                                                                                                       |
| `sRef`                                                                                                | *string*                                                                                              | :heavy_minus_sign:                                                                                    | N/A                                                                                                   |                                                                                                       |
| `settings`                                                                                            | [shared.Settings](../../../sdk/models/shared/settings.md)                                             | :heavy_minus_sign:                                                                                    | N/A                                                                                                   |                                                                                                       |
| `stream`                                                                                              | *boolean*                                                                                             | :heavy_minus_sign:                                                                                    | N/A                                                                                                   |                                                                                                       |
| `svgSource`                                                                                           | *shared.SvgInputReference*                                                                            | :heavy_check_mark:                                                                                    | Remote or base64-encoded SVG source to animate.                                                       |                                                                                                       |