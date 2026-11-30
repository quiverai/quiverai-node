<!-- Start SDK Example Usage [usage] -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      model: "F-150",
      prompt: "<value>",
      reasoningEffort: "medium",
      references: [
        {
          url: "https://example.com/uploads/reference1.png",
        },
      ],
      svgSource: {
        base64: "PHN2Zy8+",
      },
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->