# Support for Native Zod JSON Attribute

## Overview
Add support for Zod's native `z.json()` validator as a configurable option in the prisma-zod-generator. When enabled through configuration, JSON fields in Prisma schemas should generate Zod schemas using `z.json()` instead of the current implementation.

## Background
- Zod provides a native `z.json()` validator for JSON data (https://zod.dev/api#json)
- The prisma-zod-generator currently handles JSON fields but may not use the native Zod JSON validator
- Users want the option to use `z.json()` for better type safety and validation

## Requirements

### Functional Requirements
1. **Configuration Flag**: Add a new configuration option to enable/disable the use of `z.json()` for JSON fields
   - Option name should be clear and consistent with existing configuration patterns
   - Default behavior should maintain backwards compatibility

2. **JSON Field Generation**: When the configuration flag is enabled:
   - JSON fields in Prisma models should generate `z.json()` in the output Zod schemas
   - This should apply to all JSON field contexts (create, update, findMany, etc.)

3. **Backwards Compatibility**: 
   - Existing projects without the flag should continue to work as before
   - The flag should be opt-in to avoid breaking changes

### Technical Requirements
1. The configuration should be added to the generator block in the Prisma schema
2. The transformer logic should check this configuration when processing JSON fields
3. Generated imports should include the JSON validator when needed

## Example Usage

### Prisma Schema Configuration
```prisma
generator zod {
  provider = "prisma-zod-generator"
  output = "./generated/zod"
  useNativeJsonType = true  // or similar configuration name
}

model User {
  id         String   @id
  metadata   Json?    // Should generate z.json() when flag is true
  settings   Json     // Should generate z.json() when flag is true
}
```

### Expected Generated Output (when enabled)
```typescript
// With useNativeJsonType = true
export const UserSchema = z.object({
  id: z.string(),
  metadata: z.json().nullable(),
  settings: z.json(),
})

// Current behavior (or when useNativeJsonType = false)
export const UserSchema = z.object({
  id: z.string(),
  metadata: JsonValueSchema.nullable(), // or current implementation
  settings: JsonValueSchema,
})
```

## Success Criteria
- Configuration flag is properly parsed from Prisma schema
- When enabled, all JSON fields use `z.json()` 
- When disabled or not present, current behavior is maintained
- Tests verify both configurations work correctly
- Documentation is updated with the new configuration option