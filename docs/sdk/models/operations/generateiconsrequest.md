# GenerateIconsRequest

## Example Usage

```typescript
import { GenerateIconsRequest } from "@quiverai/sdk/sdk/models/operations";

let value: GenerateIconsRequest = {
  iconGenerationRequest: {
    attributes: {
      viewBox: {
        height: 512,
        minX: 0,
        minY: 0,
        width: 512,
      },
    },
    model: "Malibu",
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
  },
  xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
};
```

## Fields

| Field                                                                                                                                             | Type                                                                                                                                              | Required                                                                                                                                          | Description                                                                                                                                       | Example                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `iconGenerationRequest`                                                                                                                           | [shared.IconGenerationRequest](../../../sdk/models/shared/icongenerationrequest.md)                                                               | :heavy_check_mark:                                                                                                                                | N/A                                                                                                                                               |                                                                                                                                                   |
| `xTraceId`                                                                                                                                        | *string*                                                                                                                                          | :heavy_minus_sign:                                                                                                                                | Optional client-supplied trace identifier. The API echoes this value in `X-Trace-ID` and includes it in request logs for client-side correlation. | trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N                                                                                                                  |