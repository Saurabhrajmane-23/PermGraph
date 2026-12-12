# permgraph

> TypeScript-first, composable ReBAC platform, powered by [OpenFGA](https://openfga.dev).

[![CI](https://github.com/permgraph/permgraph/actions/workflows/ci.yml/badge.svg)](https://github.com/permgraph/permgraph/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@permgraph/sdk)](https://www.npmjs.com/package/@permgraph/sdk)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

permgraph answers one question for your application: **is this allowed?** You describe who can do what as relationships between things, and permgraph decides. This model is relationship-based access control (ReBAC), the model behind Google Zanzibar.

> [!NOTE]
> permgraph is early and pre-1.0. Expect breaking changes between minor versions.

## Example

```ts
import { any, defineSchema, permgraph, type } from '@permgraph/sdk';

export const schema = defineSchema({
  user: type(),
  document: type({
    relations: { owner: ['user'], viewer: ['user'] },
    permissions: { can_view: any('owner', 'viewer') },
  }),
});

const authz = permgraph<typeof schema>({ token: process.env.permgraph_TOKEN! });

const { allowed } = await authz.check({
  subject: { type: 'user', id: 'alice' },
  relation: 'can_view',
  object: { type: 'document', id: 'roadmap' },
});
```

The SDK checks every type and relation name at compile time.

## Try it

permgraph is self-hosted. Start the stack on your machine with one command by following [Try it on this machine](https://docs.permgraph.dev/self-hosting#try-it-on-this-machine), then run your first check with the [Quickstart](https://docs.permgraph.dev/quickstart).

## Documentation

- [Quickstart](https://docs.permgraph.dev/quickstart): from an empty project to your first check.
- [Concepts](https://docs.permgraph.dev/concepts): schemas, tuples and checks.
- [SDK](https://docs.permgraph.dev/sdk) and [CLI](https://docs.permgraph.dev/cli) reference.
- [Self-hosting](https://docs.permgraph.dev/self-hosting): run the stack on your own infrastructure.

## Repository layout

| Path                 | What it is                                                |
| -------------------- | --------------------------------------------------------- |
| `packages/sdk`       | `@permgraph/sdk`, the TypeScript SDK                        |
| `packages/go-cli`    | The `permgraph` CLI                                         |
| `services/runtime`   | Go service that answers checks and stores tuples          |
| `services/control`   | Control plane API: organizations, projects, keys, schemas |
| `services/dashboard` | Next.js dashboard                                         |
| `services/docs`      | The documentation site                                    |
| `deploy`             | Compose stack for self-hosting                            |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security issues as described in [SECURITY.md](SECURITY.md).

## License

[MIT](LICENSE). Third-party code keeps its notices in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
