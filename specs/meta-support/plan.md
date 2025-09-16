# Zod .meta() Support Implementation Plan

## Overview

Add comprehensive support for Zod's `.meta()` method to prisma-zod-generator, allowing developers to define metadata on models, fields, and enums through `@zod.meta()` directives in Prisma schemas. This metadata will be preserved in generated Zod schemas for use with OpenAPI generators, AI agents, and documentation tools.

## Current State Analysis

The generator currently:
- Only processes field-level comments for @zod directives
- Has no model or enum comment processing
- Does not generate any `.meta()` calls
- Has comprehensive @zod directive parsing infrastructure that can be extended

### Key Discoveries:
- Comment extraction only works at field level: `src/parsers/zodComments.ts:46`
- @zod directive parsing is sophisticated and extensible: `src/parsers/zodComments.ts:359-442`
- Schema generation happens in `src/transformer.ts` with clear integration points
- No existing `.meta()` support anywhere in the codebase

## Desired End State

After implementation:
- configuration option for 'commentsAsMeta' which will use prisma comments to construct meta if no `@zod.meta()` is defined
- `@zod.meta()` will override prisma comments if present
- `@zod.meta()` directives can be added to models, fields, and enums
- Generated Zod schemas include `.meta()` calls with parsed metadata
- Backward compatibility is maintained
- Feature is configurable via generator options

### Verification:
- Generated schemas contain `.meta()` calls with correct metadata
- OpenAPI generators can consume the metadata
- All existing tests pass
- New feature tests pass

## What We're NOT Doing

- Not adding runtime validation of metadata content
- Not automatically generating metadata from database constraints
- Not supporting metadata on Prisma types or views
- Not changing the default behavior (feature is opt-in)
- Not breaking existing @zod directives

## Implementation Approach

We'll extend the existing @zod directive infrastructure to support `.meta()` while maintaining backward compatibility. The implementation will be incremental and testable at each phase.

## Phase 1: Extend Comment Extraction for Models and Enums

### Overview
Add infrastructure to extract and store comments from models and enums, not just fields.

### Changes Required:

#### 1. Comment Extraction Enhancement
**File**: `src/parsers/zodComments.ts`
**Changes**: Add functions to extract model and enum comments

```typescript
// Add after extractFieldComments (line 87)
export function extractModelComments(models: DMMF.Model[]): Map<string, string> {
  const modelComments = new Map<string, string>();
  for (const model of models) {
    if (model.documentation) {
      modelComments.set(model.name, model.documentation);
    }
  }
  return modelComments;
}

export function extractEnumComments(enums: DMMF.DatamodelEnum[]): Map<string, string> {
  const enumComments = new Map<string, string>();
  for (const enumDef of enums) {
    if (enumDef.documentation) {
      enumComments.set(enumDef.name, enumDef.documentation);
    }
  }
  return enumComments;
}
```

#### 2. Zod Integration Update
**File**: `src/helpers/zod-integration.ts`
**Changes**: Process model and enum comments along with field comments

```typescript
// Modify processModelsWithZodIntegration (line 54)
// Add parameters for model and enum comments
export function processModelsWithZodIntegration(
  models: DMMF.Model[],
  enums: DMMF.DatamodelEnum[],
  config: ConfigInput
): ProcessedModels {
  const fieldComments = extractFieldComments(models);
  const modelComments = extractModelComments(models);  // New
  const enumComments = extractEnumComments(enums);    // New
  // ... rest of processing
}
```

### Success Criteria:

#### Automated Verification:
- [x] Compilation succeeds: `pnpm exec tsc`
- [ ] Existing tests pass: `pnpm test`
- [ ] New unit tests for comment extraction pass

#### Manual Verification:
- [x] Model comments are extracted correctly
- [x] No regression in field comment extraction

---

## Phase 2: Parse @zod.meta() Directives and Comments as Meta

### Overview
Add parsing support for the new `@zod.meta()` directive syntax and handle regular Prisma comments as metadata when `commentsAsMeta` is enabled.

### Changes Required:

#### 1. Meta Directive Parser
**File**: `src/parsers/zodComments.ts`
**Changes**: Add meta-specific parsing logic with multiline support

```typescript
// Add new interface after existing interfaces (around line 30)
export interface ZodMetaDirective {
  type: 'meta';
  metadata: Record<string, any>;
}

// Add parser function (after line 442)
export function parseMetaDirective(comment: string): ZodMetaDirective | null {
  const metaMatch = comment.match(/@zod\.meta\s*\(\s*(\{[\s\S]*?\})\s*\)/i);
  if (!metaMatch) return null;
  
  try {
    // Parse the JSON-like object syntax
    const metaString = metaMatch[1];
    // Use safe JSON parsing with eval fallback for complex objects
    const metadata = evaluateMetaObject(metaString);
    return { type: 'meta', metadata };
  } catch (error) {
    console.warn(`Failed to parse @zod.meta directive: ${error}`);
    return null;
  }
}

function evaluateMetaObject(metaString: string): Record<string, any> {
  // Safely evaluate the metadata object
  // Handle both JSON and JavaScript object syntax
  try {
    return JSON.parse(metaString);
  } catch {
    // Fallback to safe eval for JavaScript syntax
    return Function(`"use strict"; return (${metaString})`)();
  }
}

// Extract plain comment text for commentsAsMeta feature
export function extractPlainComment(comment: string): string | null {
  // Remove @zod directives and extract plain comment text
  // Handle multiline comments properly
  const lines = comment.split('\n');
  const plainLines: string[] = [];
  
  for (const line of lines) {
    // Skip lines with @zod directives
    if (/@zod\s*\./i.test(line)) continue;
    
    // Remove leading /// or * from comment lines
    const plainLine = line.replace(/^\s*\/\/\/?\s*/, '').replace(/^\s*\*\s*/, '');
    if (plainLine.trim()) {
      plainLines.push(plainLine);
    }
  }
  
  return plainLines.length > 0 ? plainLines.join(' ').trim() : null;
}
```

#### 2. Integration with Existing Parsing
**File**: `src/parsers/zodComments.ts`
**Changes**: Integrate meta parsing into main flow

```typescript
// Modify hasZodAnnotation function (line 169)
export function hasZodAnnotation(comment: string): boolean {
  return /@zod\s*\./i.test(comment) || /@zod\.meta\s*\(/i.test(comment);
}
```

### Success Criteria:

#### Automated Verification:
- [ ] Unit tests for meta directive parsing pass
- [ ] Multiline comment parsing works correctly
- [ ] Plain comment extraction removes @zod directives properly
- [ ] Complex metadata objects parse correctly
- [ ] Invalid syntax is handled gracefully
- [x] TypeScript compilation succeeds: `pnpm exec tsc`

#### Manual Verification:
- [ ] Can parse simple metadata: `@zod.meta({ description: "test" })`
- [ ] Can parse complex metadata: `@zod.meta({ description: "test", deprecated: true })`
- [ ] Multiline comments are properly joined when extracted as plain text
- [ ] Error handling works for malformed metadata

---

## Phase 3: Integrate .meta() into Schema Generation

### Overview
Modify schema generation to append `.meta()` calls where appropriate.

### Changes Required:

#### 1. Transformer Meta Support
**File**: `src/transformer.ts`
**Changes**: Add methods to generate `.meta()` calls with commentsAsMeta support

```typescript
// Add after constructor (around line 40)
private modelMetadata: Map<string, any> = new Map();
private enumMetadata: Map<string, any> = new Map();
private fieldMetadata: Map<string, Map<string, any>> = new Map();

// Add helper method (around line 2500)
private generateMetaCall(metadata: any): string {
  if (!metadata || Object.keys(metadata).length === 0) return '';
  return `.meta(${JSON.stringify(metadata, null, 2)})`;
}

// Add method to process metadata based on configuration
private processMetadataForEntity(
  documentation: string | undefined,
  entityName: string,
  entityType: 'model' | 'enum' | 'field'
): Record<string, any> | null {
  const config = this.configModel;
  
  // First check for explicit @zod.meta directive
  const metaDirective = parseMetaDirective(documentation || '');
  if (metaDirective) {
    return metaDirective.metadata;
  }
  
  // If commentsAsMeta is enabled and no @zod.meta found, use plain comment
  if (config.commentsAsMeta && documentation) {
    const plainComment = extractPlainComment(documentation);
    if (plainComment) {
      return { description: plainComment };
    }
  }
  
  return null;
}

// Add method to extract metadata during initialization
private extractMetadata(): void {
  // Process model comments for metadata
  for (const model of this.models) {
    const metadata = this.processMetadataForEntity(
      model.documentation,
      model.name,
      'model'
    );
    if (metadata) {
      this.modelMetadata.set(model.name, metadata);
    }
  }
  
  // Process enum comments
  for (const enumDef of this.enums) {
    const metadata = this.processMetadataForEntity(
      enumDef.documentation,
      enumDef.name,
      'enum'
    );
    if (metadata) {
      this.enumMetadata.set(enumDef.name, metadata);
    }
  }
  
  // Process field metadata (handled separately during field processing)
}
```

#### 2. Enum Schema Generation
**File**: `src/transformer.ts`
**Changes**: Add `.meta()` to enum schemas (line 986)

```typescript
// Modify generateEnumSchemas method
const metaCall = this.generateMetaCall(this.enumMetadata.get(name));
return `z.enum([${values.map((v) => `'${v}'`).join(', ')}])${metaCall}`;
```

#### 3. Object Schema Generation
**File**: `src/transformer.ts`
**Changes**: Add `.meta()` to object schemas (line 2059)

```typescript
// Modify addFinalWrappers method
const metaCall = this.generateMetaCall(this.modelMetadata.get(this.currentModel));
let base = this.wrapWithZodObject(fields) + '.strict()' + metaCall;
```

#### 4. Field Schema Generation
**File**: `src/transformer.ts`
**Changes**: Add `.meta()` to field schemas with commentsAsMeta support (line 1495)

```typescript
// Modify wrapWithZodValidators method
// Process field metadata considering both @zod.meta and commentsAsMeta
const fieldDoc = field.documentation || enhancedField?.comment;
const fieldMeta = this.processMetadataForEntity(
  fieldDoc,
  field.name,
  'field'
);

if (fieldMeta) {
  line = line + this.generateMetaCall(fieldMeta);
}
```

### Success Criteria:

#### Automated Verification:
- [ ] Generated schemas include `.meta()` calls: `pnpm prisma generate`
- [ ] TypeScript compilation of generated schemas succeeds
- [ ] Integration tests pass with metadata
- [ ] No linting errors: `pnpm lint`

#### Manual Verification:
- [ ] Model schemas have `.meta()` when directive is present
- [ ] Enum schemas have `.meta()` when directive is present  
- [ ] Field schemas have `.meta()` when directive is present
- [ ] Metadata content is correctly preserved

---

## Phase 4: Add Configuration Options

### Overview
Make the `.meta()` feature configurable through generator options.

### Changes Required:

#### 1. Configuration Schema
**File**: `src/config/schema.ts`
**Changes**: Add meta configuration options

```typescript
// Add to generatorConfigSchema properties (around line 80)
generateMetadata: {
  type: 'boolean',
  default: true,
  description: 'Whether to generate .meta() calls from @zod.meta directives'
},
commentsAsMeta: {
  type: 'boolean',
  default: false,
  description: 'Use Prisma comments as .meta({ description }) when no @zod.meta is present'
},
includeDefaultMetadata: {
  type: 'boolean', 
  default: false,
  description: 'Whether to include default metadata (name, type) even without @zod.meta'
}
```

#### 2. Configuration Usage
**File**: `src/transformer.ts`
**Changes**: Respect configuration settings

```typescript
// Check configuration before generating meta
private generateMetaCall(metadata: any): string {
  const config = this.configModel;
  if (!config.generateMetadata) return '';
  
  if (!metadata && !config.includeDefaultMetadata) return '';
  
  // Generate metadata based on configuration
  const finalMeta = { ...metadata };
  if (config.includeDefaultMetadata) {
    // Add default fields
  }
  
  return `.meta(${JSON.stringify(finalMeta)})`;
}
```

### Success Criteria:

#### Automated Verification:
- [ ] Configuration parsing works: `pnpm test:config`
- [ ] Feature can be disabled via config
- [ ] Default behavior unchanged when disabled
- [ ] Configuration validation passes

#### Manual Verification:
- [ ] generateMetadata: false prevents `.meta()` generation
- [ ] commentsAsMeta: true uses plain comments as description metadata
- [ ] @zod.meta() overrides commentsAsMeta when both are present
- [ ] includeDefaultMetadata adds default fields

---

## Phase 5: Testing and Documentation

### Overview
Add comprehensive tests and update documentation.

### Changes Required:

#### 1. Unit Tests
**File**: Create `src/parsers/__tests__/meta-parser.test.ts`
**Changes**: Test meta directive parsing and commentsAsMeta feature

```typescript
describe('Meta Directive Parser', () => {
  it('parses simple metadata', () => {
    const result = parseMetaDirective('/// @zod.meta({ description: "test" })');
    expect(result).toEqual({ type: 'meta', metadata: { description: 'test' }});
  });
  
  it('parses complex metadata', () => {
    const result = parseMetaDirective('/// @zod.meta({ description: "test", deprecated: true, version: 2 })');
    expect(result?.metadata).toMatchObject({ 
      description: 'test',
      deprecated: true,
      version: 2
    });
  });
  
  it('handles multiline comments', () => {
    const comment = `/// This is a multiline
/// comment that should be
/// properly joined`;
    const result = extractPlainComment(comment);
    expect(result).toEqual('This is a multiline comment that should be properly joined');
  });
  
  it('removes @zod directives when extracting plain comments', () => {
    const comment = `/// This is a description
/// @zod.min(5)
/// with more text`;
    const result = extractPlainComment(comment);
    expect(result).toEqual('This is a description with more text');
  });
  
  it('handles @zod.meta() in multiline comments', () => {
    const comment = `/// @zod.meta({
///   description: "Multi-line meta",
///   deprecated: true
/// })`;
    const result = parseMetaDirective(comment);
    expect(result?.metadata).toMatchObject({
      description: 'Multi-line meta',
      deprecated: true
    });
  });
});

describe('CommentsAsMeta Integration', () => {
  it('uses plain comment as description when commentsAsMeta is enabled', () => {
    const config = { commentsAsMeta: true };
    const comment = '/// This is a user model';
    
    // When no @zod.meta is present
    const metaDirective = parseMetaDirective(comment);
    expect(metaDirective).toBeNull();
    
    // Extract plain comment for metadata
    const plainComment = extractPlainComment(comment);
    expect(plainComment).toEqual('This is a user model');
    
    // Should generate metadata
    const metadata = { description: plainComment };
    expect(metadata).toEqual({ description: 'This is a user model' });
  });
  
  it('@zod.meta() overrides commentsAsMeta', () => {
    const comment = `/// This is a regular comment
/// @zod.meta({ description: "Override description", custom: true })`;
    
    // @zod.meta should take precedence
    const metaDirective = parseMetaDirective(comment);
    expect(metaDirective?.metadata).toMatchObject({
      description: 'Override description',
      custom: true
    });
  });
});
```

#### 2. Integration Tests
**File**: Create `tests/meta-generation.test.ts`
**Changes**: Test end-to-end meta generation

```typescript
describe('Meta Generation Integration', () => {
  it('generates .meta() for models with @zod.meta()', async () => {
    const schema = `
      /// @zod.meta({ description: "User model", version: 1 })
      model User {
        id Int @id
        email String
      }
    `;
    
    const output = await generateWithSchema(schema);
    expect(output.userSchema).toContain('.meta({');
    expect(output.userSchema).toContain('description: "User model"');
    expect(output.userSchema).toContain('version: 1');
  });
  
  it('uses comments as meta when commentsAsMeta is enabled', async () => {
    const schema = `
      /// This is a user model
      /// with multiple lines
      model User {
        id Int @id
        /// User's email address
        email String
      }
    `;
    
    const output = await generateWithSchema(schema, { commentsAsMeta: true });
    expect(output.userSchema).toContain('.meta({');
    expect(output.userSchema).toContain('description: "This is a user model with multiple lines"');
    expect(output.userFieldEmail).toContain('description: "User\'s email address"');
  });
  
  it('@zod.meta() overrides commentsAsMeta', async () => {
    const schema = `
      /// Regular comment
      /// @zod.meta({ description: "Override", custom: true })
      model User {
        id Int @id
      }
    `;
    
    const output = await generateWithSchema(schema, { commentsAsMeta: true });
    expect(output.userSchema).toContain('description: "Override"');
    expect(output.userSchema).toContain('custom: true');
    expect(output.userSchema).not.toContain('Regular comment');
  });
  
  it('handles multiline @zod.meta()', async () => {
    const schema = `
      /// @zod.meta({
      ///   description: "Complex model",
      ///   deprecated: true,
      ///   tags: ["important", "v2"]
      /// })
      model User {
        id Int @id
      }
    `;
    
    const output = await generateWithSchema(schema);
    expect(output.userSchema).toContain('description: "Complex model"');
    expect(output.userSchema).toContain('deprecated: true');
    expect(output.userSchema).toContain('tags: ["important", "v2"]');
  });
  
  it('generates .meta() for enums', async () => {
    const schema = `
      /// @zod.meta({ description: "User roles" })
      enum Role {
        USER
        ADMIN
      }
    `;
    
    const output = await generateWithSchema(schema);
    expect(output.roleEnum).toContain('.meta({');
    expect(output.roleEnum).toContain('description: "User roles"');
  });
});
```

#### 3. Documentation
**File**: `README.md`
**Changes**: Add meta support documentation

```markdown
### Using @zod.meta() Directive

Add metadata to your schemas for documentation and tooling:

\`\`\`prisma
/// @zod.meta({ description: "User model", deprecated: false })
model User {
  id    Int    @id
  /// @zod.meta({ description: "User email address" })  
  email String
}

/// @zod.meta({ description: "User roles" })
enum Role {
  USER
  ADMIN
}
\`\`\`

### Using Comments as Metadata

Enable the `commentsAsMeta` option to automatically use Prisma comments as descriptions:

\`\`\`prisma
generator zod {
  provider = "prisma-zod-generator"
  output   = "./generated/schemas"
  
  commentsAsMeta = true  // Enable automatic comment-to-meta conversion
}

/// This comment becomes a description in .meta()
model User {
  id    Int    @id
  /// This field comment also becomes metadata
  email String
  /// Regular comment here
  /// @zod.meta({ description: "Override comment", custom: true })  // @zod.meta takes precedence
  name  String
}
\`\`\`

Generated output with `commentsAsMeta: true`:
\`\`\`typescript
const UserSchema = z.object({
  id: z.number(),
  email: z.string().meta({ description: "This field comment also becomes metadata" }),
  name: z.string().meta({ description: "Override comment", custom: true })
}).meta({ description: "This comment becomes a description in .meta()" })
\`\`\`

### Configuration Options

- `generateMetadata` (default: `true`) - Enable/disable .meta() generation
- `commentsAsMeta` (default: `false`) - Use Prisma comments as .meta({ description })
- `includeDefaultMetadata` (default: `false`) - Add default metadata even without directives
```

### Success Criteria:

#### Automated Verification:
- [ ] All unit tests pass: `pnpm test`
- [ ] Integration tests pass: `pnpm test:integration`
- [ ] Test coverage meets threshold
- [ ] Documentation builds correctly

#### Manual Verification:
- [ ] Examples in documentation work
- [ ] Feature is clearly explained
- [ ] Migration guide for existing users
- [ ] Edge cases are documented

---

## Testing Strategy

### Unit Tests:
- Meta directive parsing with various syntax
- Multiline comment handling and joining
- Plain comment extraction with @zod directive removal
- Comment extraction for models/enums
- Configuration option handling (especially commentsAsMeta)
- Meta call generation
- Priority testing (@zod.meta vs commentsAsMeta)

### Integration Tests:
- End-to-end generation with meta directives
- commentsAsMeta feature with multiline comments
- @zod.meta() override behavior
- Backward compatibility with existing schemas
- Configuration option effects
- Complex nested schemas with metadata
- Enum metadata generation
- Field metadata generation

### Manual Testing Steps:
1. Create test Prisma schema with various @zod.meta directives and multiline comments
2. Run `pnpm prisma generate` with different configuration options
3. Verify generated schemas have correct `.meta()` calls
4. Test commentsAsMeta with:
   - Single-line comments
   - Multi-line comments  
   - Mixed comments with @zod directives
   - @zod.meta() override scenarios
5. Test with OpenAPI generator to confirm metadata usage
6. Test with all configuration combinations:
   - commentsAsMeta: true/false
   - generateMetadata: true/false
   - includeDefaultMetadata: true/false

## Performance Considerations

- Metadata parsing happens at generation time (no runtime impact)
- JSON parsing of metadata should be cached if same comment processed multiple times
- Large metadata objects should be formatted for readability

## Migration Notes

- Feature is backward compatible (opt-in by default)
- Existing @zod directives continue to work unchanged
- Users can gradually adopt @zod.meta() directives
- No changes needed to existing Prisma schemas

## References

- Original issue: GitHub issue provided by user
- Zod documentation: https://zod.dev/?id=meta
- Similar implementation: N/A (first implementation of this feature)
- Test schemas: `/prisma/schema.prisma`