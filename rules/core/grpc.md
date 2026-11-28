---
description: Core gRPC / Protobuf — field population, backward compatibility (C6). Only for repos with .proto files.
globs: "**/*.proto, **/Protos/**, **/*GrpcService*.cs, **/*GrpcClient*.cs"
---

Applies only to repos that define or consume `.proto` contracts.

## C6.1 Field Population
Every field added to a proto message is populated by the server implementation. A declared but never assigned
field always returns its default (`0`, `false`, empty), which is a silent data bug. Before calling a proto change
done, check the server-side mapping sets the new field.

## C6.2 Backward Compatibility [Must]
- Never change an existing field number: it breaks deployed clients.
- New fields use the next free number. Never reuse the number of a removed field.
- Removing a field: mark its number and name `reserved` so nobody reuses them.
