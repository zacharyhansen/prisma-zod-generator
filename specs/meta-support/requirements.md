# Zod .meta() Support Requirements

## Overview
Add support for defining .meta() properties on Zod schemas generated from Prisma models, fields, and enums. This feature will allow developers to add metadata directly in their Prisma schema that will be preserved in the generated Zod schemas.

## Problem Statement
Zod 4 now exposes the meta object to enhance schema organization and definition. Currently, prisma-zod-generator doesn't provide a way to add metadata to generated schemas, which limits their usefulness for:

1. **AI/Agent Context**: Providing AI agents and other consumers context on the usage of schemas and fields
2. **OpenAPI Documentation**: Many OpenAPI doc generators (e.g., orpc) leverage the meta object to automatically produce OpenAPI spec definitions for deprecation and descriptions
3. **Centralized Information**: Centralizing information about models and fields in the Prisma definition that can be utilized downstream

## Proposed Solution

### Syntax
Use special comments with @zod directive to define metadata:

```prisma
/// @zod.meta({ description: "This is a model description", deprecated: true })
model Api {
  id              String   @id @default(dbgenerated("gen_random_uuid()")) @db.Uuid
  organization_id String   @default(dbgenerated("(current_setting('request.jwt.claims', true)::json->>'organization_id')::uuid")) @db.Uuid
  role_name       String
  /// This is a test
  /// @zod.meta({ description: "The updated at date" })
  updated_at      DateTime @default(now()) @updatedAt
}

/// @zod.meta({ description: "User role enumeration" })
enum Role {
  ADMIN
  USER
}
```

### Generated Output
The above Prisma schema should generate:

```typescript
const apiSchema = z.object({
    id: z.string(),
    organization_id: z.string(),
    role_name: z.string(),
    updated_at: z
        .string()
        .meta({ description: "The updated at date" }),
}).meta({ description: "This is a model description", deprecated: true })

const roleSchema = z.enum(["ADMIN", "USER"])
    .meta({ description: "User role enumeration" })
```

## Feature Requirements

### Must Have
1. Support @zod.meta() directive for:
   - Models (applies to the entire schema object)
   - Fields (applies to individual field validators)
   - Enums (applies to the enum schema)

2. Parse and validate JSON-like metadata syntax
3. Preserve metadata through all generated schema variations (base, create, update, etc.)
4. Support common metadata properties:
   - description (string)
   - deprecated (boolean)
   - Any other valid JSON properties

### Nice to Have
1. Default behavior: Convert regular triple-slash comments (///) to description metadata when no explicit @zod.meta is provided
2. Validation of metadata syntax during generation
3. Support for nested metadata objects

## Technical Constraints
1. Must maintain backward compatibility with existing generated schemas
2. Should not break existing @zod directives and modifiers
3. Generated code must be valid TypeScript
4. Metadata should be preserved across all schema variants (e.g., CreateInput, UpdateInput)

## Success Criteria
1. Can add .meta() to model schemas
2. Can add .meta() to field schemas
3. Can add .meta() to enum schemas
4. Generated schemas work with OpenAPI generators that consume Zod metadata
5. All existing tests pass
6. New feature is properly documented

## Out of Scope
- Runtime validation of metadata content
- Automatic generation of metadata from database constraints
- Support for metadata on other Prisma constructs (e.g., types, views)