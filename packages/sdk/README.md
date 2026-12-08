# @keon/sdk

TypeScript client for Keon Runtime. Client-side checks are not server authorization or evidence of an effect.

See the [main README](../../README.md) for complete documentation.

## Quick Start

```typescript
import { KeonClient } from '@keon/sdk';

const client = new KeonClient({
  baseUrl: 'https://api.keon.systems/runtime/v1',
  apiKey: 'your-api-key',
});

// Decide and execute
const result = await client.decideAndExecute({
  tenantId: 'tenant-123',
  actorId: 'user-456',
  action: 'execute_workflow',
  resourceType: 'workflow',
  resourceId: 'workflow-789',
  parameters: { workflowId: 'workflow-789' },
});
```

## Features

- **Client validation** — see the [one unit-tested client check](../../README.md#-core-principles) on the execution request; it is not a server-side control.
- **Transport retries** — retry limits are not an execution idempotency guarantee.
- ✅ **Structured errors** - Typed exceptions for precise error handling
- ✅ **Runtime validation** - Zod-based schema validation
- ✅ **TypeScript first** - Full type safety and IntelliSense

## License

MIT
