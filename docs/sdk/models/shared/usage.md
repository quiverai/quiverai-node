# Usage

## Example Usage

```typescript
import { Usage } from "@quiverai/sdk/sdk/models/shared";

let value: Usage = {
  inputTokens: 979796,
  outputTokens: 787440,
  totalTokens: 860864,
};
```

## Fields

| Field                                                                           | Type                                                                            | Required                                                                        | Description                                                                     |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `inputTokens`                                                                   | *number*                                                                        | :heavy_check_mark:                                                              | N/A                                                                             |
| `inputTokensDetails`                                                            | [shared.InputTokensDetails](../../../sdk/models/shared/inputtokensdetails.md)   | :heavy_minus_sign:                                                              | N/A                                                                             |
| `outputTokens`                                                                  | *number*                                                                        | :heavy_check_mark:                                                              | N/A                                                                             |
| `outputTokensDetails`                                                           | [shared.OutputTokensDetails](../../../sdk/models/shared/outputtokensdetails.md) | :heavy_minus_sign:                                                              | N/A                                                                             |
| `totalTokens`                                                                   | *number*                                                                        | :heavy_check_mark:                                                              | N/A                                                                             |