# Icons

## Overview

Generate and edit first-class icon SVGs.

### Available Operations

* [editIcon](#editicon) - Edit icon
* [generateIcons](#generateicons) - Generate icons

## editIcon

Edits one icon SVG from an existing SVG source. Set at least one of `prompt`, `stroke`, or `attributes.viewBox`. Use `prompt` for an instruction such as changing the background, or `stroke` to set exact stroke values. Send `prompt` and `stroke` in separate requests. Set `attributes.viewBox` to resize the icon on its own or with either edit. Pass a saved `sRef` to reuse its style. If your organization has no access to a model that supports Icons, the API returns 404 `invalid_request`. If your organization has access but your key excludes the requested operation or model, the API returns 403.

### Example Usage: animationSvgSourceInvalid

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="animationSvgSourceInvalid" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: animationSvgSourceTooLarge

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="animationSvgSourceTooLarge" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: animationSvgSourceUnsupported

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="animationSvgSourceUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: edit

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="edit" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      model: "arrow-2.5",
      prompt: "Make the outline rounder",
      svgSource: {
        url: "https://example.com/uploads/icon.svg",
      },
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      model: "arrow-2.5",
      prompt: "Make the outline rounder",
      svgSource: {
        url: "https://example.com/uploads/icon.svg",
      },
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: inferenceRegionUnsupported

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="inferenceRegionUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: invalidRequestBody

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="invalidRequestBody" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: invalidRequestImage

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="invalidRequestImage" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: invalid_request

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="invalid_request" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: maxOutputTokensExceeded

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="maxOutputTokensExceeded" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: modelAnimationUnsupported

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="modelAnimationUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: modelOperationUnsupported

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="modelOperationUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: previousResponseIdUnsupported

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="previousResponseIdUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: reasoningStateUnavailable

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="reasoningStateUnavailable" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: referenceImagePayloadEmpty

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="referenceImagePayloadEmpty" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: referenceImagePayloadNotBase64

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="referenceImagePayloadNotBase64" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: referenceImagePayloadTooLarge

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="referenceImagePayloadTooLarge" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```
### Example Usage: tooManyReferenceImages

<!-- UsageSnippet language="typescript" operationID="editIcon" method="post" path="/v1/icons/edits" example="tooManyReferenceImages" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.editIcon({
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsEditIcon } from "@quiverai/sdk/funcs/iconsEditIcon.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsEditIcon(quiverAI, {
    iconEditRequest: {
      attributes: {
        viewBox: {
          height: 512,
          minX: 0,
          minY: 0,
          width: 512,
        },
      },
      model: "arrow-2.5",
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
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsEditIcon failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.EditIconRequest](../../sdk/models/operations/editiconrequest.md)                                                                                                   | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.EditIconResponse](../../sdk/models/operations/editiconresponse.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |

## generateIcons

Generates one or more icon SVGs from subject prompts. Use `style` to describe a shared look for all subjects or `sRef` to reuse a saved style. Only one of `style` and `sRef` can be non-null. Set `allow_styles` to `true` to request a saved style. If your storage policy permits the save, reuse the returned `sRef` in later requests. If your organization has no access to a model that supports Icons, the API returns 404 `invalid_request`. If your organization has access but your key excludes the requested operation or model, the API returns 403.

### Example Usage: animationSvgSourceInvalid

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="animationSvgSourceInvalid" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: animationSvgSourceTooLarge

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="animationSvgSourceTooLarge" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: animationSvgSourceUnsupported

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="animationSvgSourceUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: generate

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="generate" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      model: "arrow-2.5",
      prompt: "Rounded monochrome line icons for a work dashboard",
      subjects: [
        {
          text: "Inbox",
        },
        {
          text: "Calendar",
        },
      ],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      model: "arrow-2.5",
      prompt: "Rounded monochrome line icons for a work dashboard",
      subjects: [
        {
          text: "Inbox",
        },
        {
          text: "Calendar",
        },
      ],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: inferenceRegionUnsupported

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="inferenceRegionUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: inlineStyle

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="inlineStyle" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      model: "arrow-2.5",
      style: {
        attributes: {
          lineCap: "round",
          outlineSolid: "outline",
          strokeWidth: 2,
          viewboxSize: 24,
        },
        prompt: "Simple dashboard icons with rounded corners and generous spacing",
      },
      subjects: [
        {
          text: "Inbox",
        },
        {
          text: "Calendar",
        },
      ],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      model: "arrow-2.5",
      style: {
        attributes: {
          lineCap: "round",
          outlineSolid: "outline",
          strokeWidth: 2,
          viewboxSize: 24,
        },
        prompt: "Simple dashboard icons with rounded corners and generous spacing",
      },
      subjects: [
        {
          text: "Inbox",
        },
        {
          text: "Calendar",
        },
      ],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: invalidRequestBody

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="invalidRequestBody" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: invalidRequestImage

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="invalidRequestImage" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: invalid_request

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="invalid_request" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: maxOutputTokensExceeded

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="maxOutputTokensExceeded" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: modelAnimationUnsupported

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="modelAnimationUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: modelOperationUnsupported

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="modelOperationUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: previousResponseIdUnsupported

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="previousResponseIdUnsupported" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: reasoningStateUnavailable

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="reasoningStateUnavailable" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: referenceImagePayloadEmpty

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="referenceImagePayloadEmpty" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: referenceImagePayloadNotBase64

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="referenceImagePayloadNotBase64" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: referenceImagePayloadTooLarge

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="referenceImagePayloadTooLarge" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: stream

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="stream" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      model: "arrow-2.5",
      stream: true,
      subjects: [
        {
          text: "Bicycle",
        },
        {
          text: "Helmet",
        },
      ],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      model: "arrow-2.5",
      stream: true,
      subjects: [
        {
          text: "Bicycle",
        },
        {
          text: "Helmet",
        },
      ],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```
### Example Usage: tooManyReferenceImages

<!-- UsageSnippet language="typescript" operationID="generateIcons" method="post" path="/v1/icons/generations" example="tooManyReferenceImages" -->
```typescript
import { QuiverAI } from "@quiverai/sdk";

const quiverAI = new QuiverAI({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await quiverAI.icons.generateIcons({
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { QuiverAICore } from "@quiverai/sdk/core.js";
import { iconsGenerateIcons } from "@quiverai/sdk/funcs/iconsGenerateIcons.js";

// Use `QuiverAICore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const quiverAI = new QuiverAICore({
  bearerAuth: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await iconsGenerateIcons(quiverAI, {
    iconGenerationRequest: {
      attributes: null,
      model: "arrow-2.5",
      reasoningEffort: "medium",
      style: {
        references: null,
      },
      subjects: [],
    },
    xTraceId: "trace_01J9AZ3XJ7D5S9ZV2Q5Z8E1A4N",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("iconsGenerateIcons failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GenerateIconsRequest](../../sdk/models/operations/generateiconsrequest.md)                                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GenerateIconsResponse](../../sdk/models/operations/generateiconsresponse.md)\>**

### Errors

| Error Type      | Status Code     | Content Type    |
| --------------- | --------------- | --------------- |
| errors.SDKError | 4XX, 5XX        | \*/\*           |