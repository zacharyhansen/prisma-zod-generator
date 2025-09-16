# Native Zod JSON Support Implementation Plan

## Overview

Implement support for Zod's native `z.json()` validator as a configurable option in prisma-zod-generator. When enabled, JSON fields in Prisma schemas will generate `z.json()` instead of the current custom `JsonValueSchema` implementation.

## Current State Analysis

The generator currently handles JSON fields using a custom recursive schema implementation:
- **Location**: `src/helpers/json-helpers.ts:25-37`
- **Implementation**: Custom `JsonValueSchema` using recursive `z.lazy()` unions
- **Usage**: Referenced as `jsonSchema` in transformer (`src/transformer.ts:1276`)
- **Import handling**: Dynamic imports based on output mode (minimal vs full)

### Key Discoveries:
- JSON fields are detected and wrapped with validators in `src/transformer.ts:1274-1276`
- The custom JsonValueSchema provides recursive validation for nested JSON structures
- Import paths are handled differently for minimal mode vs full mode (`src/transformer.ts:1937-1950`)
- The hasJson flag tracks whether JSON helpers are needed

## Desired End State

After implementation, users can enable native `z.json()` validation through a generator configuration flag. When enabled:
- JSON fields generate `z.json()` instead of `JsonValueSchema`
- No json-helpers file is generated when using native mode
- Backwards compatibility is maintained for existing projects

### Verification:
- Generated schemas use `z.json()` when flag is enabled
- Generated schemas use `JsonValueSchema` when flag is disabled/absent
- No breaking changes for existing users
- Tests pass for both configurations

## What We're NOT Doing

- Changing the default behavior (remains backwards compatible)
- Removing the existing JsonValueSchema implementation
- Modifying how JSON null sentinels (DbNull/JsonNull) are handled
- Changing the behavior of InputJsonValueSchema or NullableJsonValue

## Implementation Approach

Add a new generator configuration option `useNativeJsonType` that switches between the custom JsonValueSchema and native z.json(). The transformer will check this flag when generating JSON field validators and adjust imports accordingly.

## Phase 1: Add Configuration Option

### Overview
Add the new configuration flag to the generator options system and ensure it's properly parsed and validated.

### Changes Required:

#### 1. Configuration Schema
**File**: `src/config/generator-options.ts`
**Changes**: 
- Add `useNativeJsonType?: boolean` to `ExtendedGeneratorOptions` interface
- Add parsing logic in `parseGeneratorOptions()` function
- Default to `false` for backwards compatibility

#### 2. Configuration Types
**File**: `src/config/parser.ts`
**Changes**:
- Add `useNativeJsonType?: boolean` to `GeneratorConfig` interface
- Ensure proper type propagation through the system

#### 3. Configuration Processing
**File**: `src/config/generator-options.ts`
**Changes**:
- Add handling in `convertGeneratorOptionsToConfigurationOverrides()` to map the option

### Success Criteria:

#### Automated Verification:
- [ ] TypeScript compilation passes: `pnpm exec tsc`
- [ ] Configuration is properly parsed from Prisma schema

#### Manual Verification:
- [ ] Configuration option appears in generator block autocomplete
- [ ] Option value is correctly read and stored

---

## Phase 2: Implement JSON Generation Logic

### Overview
Modify the transformer to use z.json() when the flag is enabled, while maintaining the current behavior when disabled.

### Changes Required:

#### 1. Transformer JSON Handling
**File**: `src/transformer.ts`
**Changes**:
- Check `useNativeJsonType` configuration in the JSON field handling section (around line 1274)
- When enabled: use `z.json()` instead of `jsonSchema`
- When disabled: maintain current `jsonSchema` behavior
- Conditionally set `hasJson` flag only when using custom implementation

#### 2. Import Management
**File**: `src/transformer.ts`
**Changes**:
- Modify JSON import generation logic (lines 1935-1950)
- Skip json-helpers import when using native JSON
- Ensure z.json() is available from the standard zod import

#### 3. Helper File Generation
**File**: `src/transformer.ts`
**Changes**:
- Skip json-helpers.ts file generation when `useNativeJsonType` is true (around line 2170)
- Only generate helpers when custom JsonValueSchema is needed

### Success Criteria:

#### Automated Verification:
- [ ] Generated schemas compile: `pnpm exec tsc`
- [ ] Prisma generation succeeds: `pnpm prisma generate`

#### Manual Verification:
- [ ] With flag enabled: JSON fields use `z.json()`
- [ ] With flag disabled: JSON fields use `JsonValueSchema`
- [ ] No json-helpers file when using native mode
- [ ] json-helpers file exists when using custom mode

---

## Phase 3: Handle Edge Cases and Validation

### Overview
Ensure proper handling of nullable JSON fields, arrays, and special Prisma sentinels.

### Changes Required:

#### 1. Nullable JSON Fields
**File**: `src/transformer.ts`
**Changes**:
- Ensure nullable JSON fields generate `z.json().nullable()` when native mode is enabled
- Maintain proper handling of `@zod` validators with z.json()

#### 2. Wrapper Validators
**File**: `src/transformer.ts` (wrapWithZodValidators method)
**Changes**:
- Ensure custom validators (like @zod.custom()) work with z.json()
- Handle array wrapping correctly for JSON arrays

### Success Criteria:

#### Automated Verification:
- [ ] All existing tests pass: `pnpm test`
- [ ] Type checking passes: `pnpm exec tsc`

#### Manual Verification:
- [ ] Nullable JSON fields work correctly
- [ ] JSON arrays are handled properly
- [ ] Custom validators can be applied to z.json()

---

## Phase 4: Testing and Documentation

### Overview
Add comprehensive tests for the new feature and update documentation.

### Changes Required:

#### 1. Test Schema - Native JSON Mode
**File**: Create `prisma/schemas/json-native-test/schema.prisma`
**Content**:
```prisma
generator zod {
  provider = "prisma-zod-generator"
  output = "./generated"
  useNativeJsonType = true
}

model JsonTestModel {
  id              String   @id
  requiredJson    Json
  nullableJson    Json?
  jsonWithDefault Json     @default("{}")
  metadata        Json     /// @zod.custom(z.json().refine(val => val != null))
  settings        Json?    /// @zod.nullable()
  arrayOfData     Json[]
}
```

#### 2. Test Schema - Legacy Mode
**File**: Create `prisma/schemas/json-legacy-test/schema.prisma`
**Content**:
```prisma
generator zod {
  provider = "prisma-zod-generator"
  output = "./generated"
  useNativeJsonType = false  // Explicitly false to test legacy
}

model JsonTestModel {
  id              String   @id
  requiredJson    Json
  nullableJson    Json?
  jsonWithDefault Json     @default("{}")
  metadata        Json     /// @zod.custom(z.object({}).passthrough())
  settings        Json?    /// @zod.nullable()
  arrayOfData     Json[]
}
```

#### 3. Integration Test File
**File**: Create `tests/json-native-support.test.ts`
**Test Cases**:

```typescript
describe('Native JSON Support', () => {
  describe('Configuration Parsing', () => {
    test('should parse useNativeJsonType: true correctly', () => {
      // Verify config.useNativeJsonType === true
    });
    
    test('should parse useNativeJsonType: false correctly', () => {
      // Verify config.useNativeJsonType === false
    });
    
    test('should default to false when not specified', () => {
      // Verify config.useNativeJsonType === false (default)
    });
  });

  describe('Native Mode Generation (useNativeJsonType: true)', () => {
    test('should generate z.json() for required JSON field', () => {
      // Assert generated code contains: requiredJson: z.json()
    });
    
    test('should generate z.json().nullable() for nullable JSON field', () => {
      // Assert generated code contains: nullableJson: z.json().nullable()
    });
    
    test('should generate z.json().array() for JSON array field', () => {
      // Assert generated code contains: arrayOfData: z.json().array()
    });
    
    test('should not generate json-helpers.ts file', () => {
      // Assert file does not exist: generated/helpers/json-helpers.ts
    });
    
    test('should not import JsonValueSchema', () => {
      // Assert no import statement for JsonValueSchema
    });
    
    test('should apply custom validators to z.json()', () => {
      // Assert: metadata: z.json().refine(val => val != null)
    });
    
    test('should handle @zod.nullable() with z.json()', () => {
      // Assert: settings: z.json().nullable()
    });
  });

  describe('Legacy Mode Generation (useNativeJsonType: false)', () => {
    test('should generate JsonValueSchema for required JSON field', () => {
      // Assert generated code contains: requiredJson: JsonValueSchema
    });
    
    test('should generate JsonValueSchema.nullable() for nullable JSON field', () => {
      // Assert generated code contains: nullableJson: JsonValueSchema.nullable()
    });
    
    test('should generate JsonValueSchema.array() for JSON array field', () => {
      // Assert generated code contains: arrayOfData: JsonValueSchema.array()
    });
    
    test('should generate json-helpers.ts file', () => {
      // Assert file exists: generated/helpers/json-helpers.ts
    });
    
    test('should import JsonValueSchema from helpers', () => {
      // Assert import exists: import { JsonValueSchema } from './helpers/json-helpers'
    });
  });

  describe('Schema Operations', () => {
    describe('Create Operations', () => {
      test('should use z.json() in create input with native mode', () => {
        // Check JsonTestModelCreateInput schema
        // Assert: requiredJson: z.json()
      });
      
      test('should use JsonValueSchema in create input with legacy mode', () => {
        // Check JsonTestModelCreateInput schema
        // Assert: requiredJson: JsonValueSchema
      });
    });

    describe('Update Operations', () => {
      test('should use z.json() in update input with native mode', () => {
        // Check JsonTestModelUpdateInput schema
        // Assert: requiredJson: z.union([z.json(), JsonFieldUpdateOperationsInput])
      });
      
      test('should handle JSON field update operations correctly', () => {
        // Verify set, unset operations work with both modes
      });
    });

    describe('Where Operations', () => {
      test('should handle JSON filters with native mode', () => {
        // Check JsonTestModelWhereInput schema
        // Assert: path, string_contains, array_contains work
      });
    });
  });

  describe('Edge Cases', () => {
    test('should handle deeply nested JSON objects', () => {
      const deepJson = { a: { b: { c: { d: { e: "value" }}}}};
      // Test both modes handle deep nesting
    });
    
    test('should handle JSON arrays with mixed types', () => {
      const mixedArray = [1, "string", { key: "value" }, [1, 2, 3]];
      // Test both modes handle mixed arrays
    });
    
    test('should handle empty JSON objects and arrays', () => {
      // Test {}, [] in both modes
    });
    
    test('should handle JSON null vs database null correctly', () => {
      // Test null, "JsonNull", "DbNull" sentinels
    });
  });

  describe('Backwards Compatibility', () => {
    test('should not break existing projects without config', () => {
      // Generate without useNativeJsonType
      // Assert uses legacy JsonValueSchema
    });
    
    test('should allow switching between modes without errors', () => {
      // Generate with true, then false, then true again
      // Assert no compilation errors
    });
  });
});
```

#### 4. Documentation
**File**: `README.md`
**Changes**:
Add section after existing configuration options:

```markdown
### Native JSON Type Support

By default, the generator uses a custom `JsonValueSchema` for JSON fields. You can opt into using Zod's native `z.json()` validator:

```prisma
generator zod {
  provider = "prisma-zod-generator"
  output = "./generated/zod"
  useNativeJsonType = true  // Enable native z.json() usage
}
```

**Comparison:**

| Mode | Generated Code | Validation | File Size |
|------|---------------|------------|-----------|
| Legacy (default) | `JsonValueSchema` | Recursive type checking | Larger (includes helpers) |
| Native | `z.json()` | Built-in Zod validation | Smaller (no helpers) |

**Migration Guide:**

1. Add `useNativeJsonType: true` to your generator config
2. Run `pnpm prisma generate`
3. The generated schemas will now use `z.json()`
4. Remove any imports of `JsonValueSchema` from your code
5. Test your application thoroughly
```

### Success Criteria:

#### Automated Verification:
- [ ] All 25+ test cases pass: `pnpm test tests/json-native-support.test.ts`
- [ ] Generated schemas compile with native mode: `pnpm exec tsc`
- [ ] Generated schemas compile with legacy mode: `pnpm exec tsc`
- [ ] No regression in existing test suite: `pnpm test`

#### Manual Verification:
- [ ] Documentation clearly explains both modes
- [ ] Examples compile and run correctly
- [ ] Migration guide is clear and accurate
- [ ] Performance comparison documented

---

## Testing Strategy

### Unit Tests:
- **Configuration Parser Tests**:
  - Parse "true" string to boolean true
  - Parse "false" string to boolean false
  - Handle undefined/missing config (default to false)
  - Handle invalid values with error

- **Transformer Logic Tests**:
  - `getJsonSchemaString(useNativeJson: boolean)` returns correct schema
  - `shouldGenerateJsonHelpers(config)` returns correct boolean
  - Import path resolution for both modes

- **Validation Tests**:
  - z.json() accepts valid JSON
  - z.json() rejects invalid JSON
  - Custom validators chain correctly

### Integration Tests:
- **Full Generation Tests**:
  - Generate complete schema with native mode
  - Generate complete schema with legacy mode
  - Compare output files between modes
  - Verify TypeScript compilation succeeds

- **Multi-Model Tests**:
  - Multiple models with JSON fields
  - Relations between models with JSON
  - Complex nested structures

- **Provider-Specific Tests**:
  - PostgreSQL JSON/JSONB fields
  - MySQL JSON fields
  - MongoDB embedded documents

### Manual Testing Steps:
1. **Basic Functionality**:
   - Add `useNativeJsonType: true` to generator config
   - Run `pnpm prisma generate`
   - Open generated file and verify `z.json()` is used
   - Verify no json-helpers.ts file exists

2. **Legacy Mode Verification**:
   - Remove or set `useNativeJsonType: false`
   - Run `pnpm prisma generate`
   - Verify `JsonValueSchema` is used
   - Verify json-helpers.ts file exists

3. **Complex Scenarios**:
   - Test with nullable JSON: `field Json?`
   - Test with JSON arrays: `field Json[]`
   - Test with default values: `field Json @default("{}")`
   - Test with custom validators: `/// @zod.custom(...)`

4. **Runtime Validation**:
   - Create test script that validates actual JSON data
   - Test valid JSON passes validation
   - Test invalid JSON fails validation
   - Test edge cases (null, undefined, empty)

5. **Performance Testing**:
   - Measure generation time with both modes
   - Compare bundle sizes
   - Test validation performance with large JSON objects

## Performance Considerations

- Native `z.json()` may have different performance characteristics than custom implementation
- File size reduction when not generating json-helpers
- Simpler import structure in native mode

## Migration Notes

For existing users:
- No action required (backwards compatible by default)
- To adopt native JSON: add `useNativeJsonType: true` to generator config
- Can switch between modes without breaking changes
- Consider testing thoroughly before switching production schemas

## References

- Original requirements: `/specs/json-support/requirements.md`
- Zod JSON documentation: https://zod.dev/api#json
- Current JSON implementation: `src/helpers/json-helpers.ts:25-37`
- Transformer JSON handling: `src/transformer.ts:1274-1276`