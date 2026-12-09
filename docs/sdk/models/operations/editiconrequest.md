# EditIconRequest

## Example Usage

```typescript
import { EditIconRequest } from "@quiverai/sdk/sdk/models/operations";

let value: EditIconRequest = {
  iconEditRequest: {
    attributes: {
      viewBox: {
        height: 512,
        minX: 0,
        minY: 0,
        width: 512,
      },
    },
    model: "XC90",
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
  },
  xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
};
```

## Fields

| Field                                                                                                                                             | Type                                                                                                                                              | Required                                                                                                                                          | Description                                                                                                                                       | Example                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `iconEditRequest`                                                                                                                                 | [shared.IconEditRequest](../../../sdk/models/shared/iconeditrequest.md)                                                                           | :heavy_check_mark:                                                                                                                                | N/A                                                                                                                                               |                                                                                                                                                   |
| `xTraceId`                                                                                                                                        | *string*                                                                                                                                          | :heavy_minus_sign:                                                                                                                                | Optional client-supplied trace identifier. The API echoes this value in `X-Trace-ID` and includes it in request logs for client-side correlation. | trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N                                                                                                                  |