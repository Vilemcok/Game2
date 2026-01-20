# PRP: [Feature Name]

## Feature Overview
[Clear description of what needs to be built]

## Context from Feature File
[Key points from INITIAL.md or feature specification]

## Codebase Patterns to Follow
[Reference existing code patterns and conventions found in the codebase]

### Example Patterns:
- **Controllers**: [Reference existing controller patterns from Game2/Controllers/]
- **Services**: [Reference service layer patterns if applicable]
- **Models**: [Reference existing model patterns]
- **Configuration**: [Reference appsettings.json patterns]

## External Documentation
[Links to relevant documentation with specific sections]

- ASP.NET Core Docs: [URL]
- NuGet Package Docs: [URL]
- Best Practices: [URL]

## Implementation Plan

### Step 1: [Task Name]
**What**: [Description]
**How**: [Approach using existing patterns]
**Files**: [Files to create/modify]

### Step 2: [Task Name]
**What**: [Description]
**How**: [Approach]
**Files**: [Files to create/modify]

### Step 3: [Task Name]
**What**: [Description]
**How**: [Approach]
**Files**: [Files to create/modify]

## Code Examples

### Example Controller Pattern
```csharp
// Reference from existing code or external sources
[ApiController]
[Route("[controller]")]
public class ExampleController : ControllerBase
{
    // Pattern to follow
}
```

## Gotchas and Common Pitfalls
[List known issues, edge cases, or common mistakes]

- [ ] Gotcha 1: [Description and how to avoid]
- [ ] Gotcha 2: [Description and how to avoid]

## Validation Gates

### Build Validation
```bash
cd Game2
dotnet build
```

### Test Validation (if tests exist)
```bash
cd Game2
dotnet test
```

### Runtime Validation
```bash
cd Game2
dotnet run
# Test the endpoint manually or with curl
```

## Success Criteria Checklist
- [ ] Code builds without errors
- [ ] Follows existing project conventions
- [ ] All endpoints return expected responses
- [ ] Error handling implemented
- [ ] Validation works correctly
- [ ] Tests pass (if applicable)
- [ ] Validation gates all pass

## Implementation Confidence Score
[Rate 1-10 with justification]

**Score**: X/10

**Justification**: [Why this score - what context is missing or what makes it complete]
