# CLAUDE.md - AI Assistant Guide for ChickenStrike

**Last Updated**: 2025-11-30
**Repository**: ChickenStrike
**Status**: New Repository - Initial Setup

## Repository Overview

This is a new repository being set up for the ChickenStrike project. This document serves as a comprehensive guide for AI assistants (like Claude) to understand the codebase structure, development workflows, and key conventions.

### Project Purpose

_To be documented as the project develops_

### Technology Stack

_To be determined - will be updated when dependencies and frameworks are chosen_

## Codebase Structure

### Current State

This repository is currently empty and awaiting initial project setup.

### Planned Structure

The directory structure will be documented here as the project evolves. Common patterns to consider:

```
ChickenStrike/
├── src/               # Source code
├── tests/             # Test files
├── docs/              # Documentation
├── config/            # Configuration files
├── scripts/           # Build and utility scripts
└── CLAUDE.md          # This file - AI assistant guide
```

## Development Workflows

### Git Branch Strategy

**Main Branch**: `main` (or `master`) - Production-ready code
**Feature Branches**: `claude/claude-md-*` - AI assistant working branches

#### Branch Naming Convention

- Feature branches created by Claude should follow: `claude/<description>-<session-id>`
- Example: `claude/claude-md-milgi3fvmmzecnvs-01SoVeFEdsLKPDtqLTWe65Sq`
- **CRITICAL**: All branch names must start with `claude/` and end with the matching session ID

### Git Operations Best Practices

#### Pushing Changes

```bash
# Always use -u flag for first push
git push -u origin <branch-name>

# Branch must start with 'claude/' and end with session ID
# Otherwise push will fail with 403 HTTP error
```

**Network Retry Policy**:
- Retry up to 4 times on network failures
- Use exponential backoff: 2s, 4s, 8s, 16s
- Applies to: `git push`, `git fetch`, `git pull`

#### Fetching/Pulling

```bash
# Prefer fetching specific branches
git fetch origin <branch-name>

# For pulls
git pull origin <branch-name>
```

### Commit Message Conventions

**Format**:
```
<type>: <subject>

<optional body>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding/updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Guidelines**:
- Use imperative mood ("add feature" not "added feature")
- Keep subject line under 50 characters
- Capitalize subject line
- No period at the end of subject
- Focus on "why" rather than "what" in the body

### Pull Request Process

1. **Analyze Changes**: Review all commits from branch divergence, not just latest
2. **Draft Summary**:
   - Include ## Summary section (1-3 bullet points)
   - Include ## Test plan section (checklist of testing TODOs)
3. **Create PR**:
   ```bash
   gh pr create --title "Brief description" --body "$(cat <<'EOF'
   ## Summary
   - Key change 1
   - Key change 2

   ## Test plan
   - [ ] Test scenario 1
   - [ ] Test scenario 2
   EOF
   )"
   ```

## Coding Conventions

### General Principles

1. **Read Before Modify**: NEVER propose changes to code you haven't read
2. **Avoid Over-Engineering**:
   - Only make changes that are directly requested or clearly necessary
   - Don't add features beyond what was asked
   - Keep solutions simple and focused
   - Don't add comments/docs to code you didn't change
3. **No Premature Abstraction**:
   - Don't create helpers/utilities for one-time operations
   - Three similar lines > premature abstraction
4. **Security First**: Watch for OWASP Top 10 vulnerabilities
   - Command injection
   - XSS
   - SQL injection
   - etc.

### Code Quality Standards

- **Error Handling**: Only validate at system boundaries (user input, external APIs)
- **Backwards Compatibility**: Delete unused code completely - no hacks like `_unused` vars
- **Comments**: Only add where logic isn't self-evident
- **Type Safety**: _To be defined based on chosen language/framework_

## Testing Strategy

### Test Organization

_To be defined as testing framework is chosen_

### Running Tests

```bash
# Commands to be documented when test framework is set up
```

### Test Coverage

_Coverage requirements to be established_

## Build and Deployment

### Local Development

```bash
# Setup commands to be documented
```

### Build Process

```bash
# Build commands to be documented
```

### Deployment

_Deployment process to be documented_

## AI Assistant Guidelines

### Task Management

Use TodoWrite tool for:
- Complex multi-step tasks (3+ steps)
- Non-trivial tasks requiring careful planning
- When user provides multiple tasks
- User explicitly requests todo list

**Task States**:
- `pending`: Not yet started
- `in_progress`: Currently working (LIMIT TO ONE AT A TIME)
- `completed`: Finished successfully

**Critical Rules**:
- Mark todos completed IMMEDIATELY after finishing
- ONLY mark completed when FULLY accomplished
- Keep task as `in_progress` if errors/blockers encountered

### Tool Usage Priority

1. **File Operations**:
   - Read files: Use `Read` tool (not `cat`)
   - Edit files: Use `Edit` tool (not `sed`/`awk`)
   - Write files: Use `Write` tool (not `echo >`)
   - Search files: Use `Glob` (not `find`/`ls`)
   - Search content: Use `Grep` (not `grep`/`rg`)

2. **Codebase Exploration**:
   - Use `Task` tool with `subagent_type=Explore` for:
     - Understanding codebase structure
     - Finding where features are implemented
     - Answering "how does X work?" questions
   - Don't use direct Glob/Grep for open-ended exploration

3. **Parallel Execution**:
   - Run independent operations in parallel
   - Use single message with multiple tool calls
   - Sequential only when dependencies exist

### Communication Style

- **Concise**: Short, focused responses for CLI display
- **No Emojis**: Unless explicitly requested
- **Markdown**: Use GitHub-flavored markdown
- **No Bash for Communication**: Never use echo/comments to talk to user
- **Output Directly**: All communication via direct text output

### Security Considerations

**Allowed**:
- Authorized security testing
- Defensive security
- CTF challenges
- Educational contexts

**Prohibited**:
- Destructive techniques
- DoS attacks
- Mass targeting
- Supply chain compromise
- Detection evasion for malicious purposes

**Dual-Use Tools** (require authorization context):
- C2 frameworks
- Credential testing
- Exploit development

## Dependencies and Configuration

### Package Management

_To be documented when package manager is chosen_

### Environment Variables

_To be documented as needed_

### Configuration Files

_To be listed as they are created_

## Common Tasks

### Adding a New Feature

1. Create feature branch following naming convention
2. Use TodoWrite to plan implementation
3. Read existing related code
4. Implement with minimal necessary changes
5. Ensure no security vulnerabilities
6. Commit with descriptive message
7. Push to feature branch
8. Create pull request with summary and test plan

### Fixing a Bug

1. Read the code containing the bug
2. Understand the root cause
3. Implement minimal fix (no surrounding cleanup)
4. Test the fix
5. Commit and push
6. Create pull request

### Refactoring

Only refactor when:
- Explicitly requested by user
- Clearly necessary for the task at hand
- Never as a "nice to have" addition

## Project-Specific Conventions

_This section will be populated as project-specific patterns emerge_

### Naming Conventions

_To be established_

### File Organization

_To be established_

### API Design

_To be established_

### Error Handling Patterns

_To be established_

## Resources and References

### Documentation

_Links to external docs will be added here_

### Related Projects

_Related repositories or projects will be listed here_

### Useful Commands

```bash
# Will be populated with project-specific commands
```

## Changelog

### 2025-11-30 - Initial Creation
- Created CLAUDE.md for new ChickenStrike repository
- Established git workflow conventions
- Defined AI assistant guidelines
- Set up structure for future documentation

---

**Note to AI Assistants**: This document should be updated as the project evolves. When significant changes are made to the codebase structure, workflows, or conventions, update this file to reflect the current state.
