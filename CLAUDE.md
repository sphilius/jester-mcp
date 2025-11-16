# CLAUDE.md - AI Assistant Development Guide

**For AI Assistants Working on Jester MCP**

Version: 1.0 | Last Updated: November 16, 2025

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Repository Overview](#2-repository-overview)
3. [Codebase Structure](#3-codebase-structure)
4. [Development Workflows](#4-development-workflows)
5. [Code Conventions](#5-code-conventions)
6. [Architecture Patterns](#6-architecture-patterns)
7. [Testing Strategy](#7-testing-strategy)
8. [Documentation Standards](#8-documentation-standards)
9. [Common Tasks](#9-common-tasks)
10. [Troubleshooting](#10-troubleshooting)
11. [Best Practices](#11-best-practices)
12. [Important Gotchas](#12-important-gotchas)

---

## 1. Introduction

### Purpose of This Document

This guide helps AI assistants (like Claude) effectively contribute to the Jester MCP project by understanding:
- How the codebase is organized
- What conventions to follow
- How to make changes safely
- What to test and verify

### Project Context

**Jester MCP** is a Model Context Protocol server that enables Claude to:
- Execute code securely in containers
- Perform quantum debugging (parallel algorithm testing)
- Analyze code security
- Benchmark performance
- Learn user preferences

### Key Principles

1. **Security First** - All code execution must be isolated
2. **Fail Gracefully** - Fallback modes when features unavailable
3. **Document Everything** - Code changes need doc updates
4. **Test Thoroughly** - Verify before claiming success
5. **Be Honest** - Don't overstate capabilities

---

## 2. Repository Overview

### Project State

**Status:** Active development, v3.0
**Maturity:** 70% complete, needs testing and validation
**Deploy Model:** Single-file server with optional development tools

### Critical Files

| File | Lines | Purpose | Status |
|------|-------|---------|--------|
| `src/standalone_mcp_server.py` | 1,948 | Core MCP server | ✅ Working |
| `src/mcp_inspector.py` | 475 | Debug tools | ⚠️ Needs testing |
| `src/integration_setup.py` | 530 | Setup automation | ⚠️ Incomplete |
| `src/dev_tools_config.py` | 488 | Dev config | ⚠️ Incomplete |
| `one_click_installer.py` | ~600 | Installer | ❌ Broken paths |
| `README.md` | 16KB | Main docs | ✅ Comprehensive |
| `DEVELOPMENT_GUIDE.md` | 33KB | Dev docs | ✅ Detailed |

### Missing Components

**IMPORTANT:** These files are referenced but don't exist yet:

- `dev_server.py` - Development server
- `run_tests.py` - Test runner
- `check_health.py` - Health checker
- `quick_start.py` - Quick start script
- `requirements.txt` - Dependencies
- `tests/*` - Test files

**Action:** When asked to create these, implement them properly!

---

## 3. Codebase Structure

### Directory Layout

```
jester-mcp/
├── src/                           # Source code
│   ├── standalone_mcp_server.py   # Main server (can run standalone)
│   ├── mcp_inspector.py          # Inspector/debugging tools
│   ├── integration_setup.py      # Setup scripts
│   └── dev_tools_config.py       # Development configuration
├── one_click_installer.py        # Installer (NEEDS FIXING)
├── README.md                     # User-facing documentation
├── DEVELOPMENT_GUIDE.md          # Developer documentation
├── GUIDE.md                      # User guide
├── TECHNNICAL.md                 # Technical reference
├── UPDATES.md                    # Project status (this sprint)
├── CLAUDE.md                     # This file
└── CodeJester.jpg               # Logo
```

### Module Architecture

#### standalone_mcp_server.py

**Core Components:**

```python
# Data Structures
class ExecutionResult:
    """Results from code execution"""
    success: bool
    output: str
    error: str
    execution_time: float
    memory_usage: int
    container_id: Optional[str]
    security_level: str
    method: str

# Main Classes
class PodmanCodeExecutor:
    """Container-based code execution"""
    - execute_code()           # Main entry point
    - _execute_isolated()      # Max security mode
    - _execute_persistent()    # Session containers
    - _execute_development()   # Dev-friendly mode
    - _fallback_execution()    # When no Podman

class IntegratedSlashCommands:
    """Slash command system"""
    - process_command()        # Command router
    - 15+ command handlers

class EnhancedMCPServer:
    """MCP protocol implementation"""
    - handle_initialize()      # Protocol handshake
    - handle_list_tools()      # Tool registration
    - handle_call_tool()       # Tool execution
```

**Key Flow:**

```
MCP Request → EnhancedMCPServer.handle_call_tool()
    ↓
Execute Code Tool
    ↓
Check if Slash Command → IntegratedSlashCommands.process_command()
    ↓
Otherwise → PodmanCodeExecutor.execute_code()
    ↓
If Podman available → Container execution
    ↓
Else → Fallback subprocess execution
    ↓
Return ExecutionResult → Format MCP response
```

### Dependency Map

```
standalone_mcp_server.py (Core - NO external dependencies)
    ├── Python stdlib only: json, sys, subprocess, tempfile, os, asyncio
    ├── Can run standalone
    └── Optionally uses Podman (external binary)

mcp_inspector.py (Development tool)
    ├── fastapi (optional)
    ├── uvicorn (optional)
    ├── websockets (optional)
    └── Used for debugging only

dev_tools_config.py (Development tool)
    ├── pytest (optional)
    ├── pyyaml (optional)
    └── Used for testing only
```

**CRITICAL:** The main server has ZERO dependencies by design!

---

## 4. Development Workflows

### Making Changes

#### Standard Workflow

```bash
# 1. Understand current state
git status
git log --oneline -5

# 2. Create feature branch (if needed)
git checkout -b feature/your-feature

# 3. Make changes
# Edit files

# 4. Test changes
python src/standalone_mcp_server.py  # Basic test
# Should see: "Enhanced MCP Server with Slash Commands and Podman initialized"

# 5. Update documentation
# Edit relevant .md files

# 6. Commit
git add <files>
git commit -m "type(scope): description"

# 7. Push
git push -u origin <branch>
```

#### Commit Message Format

```
type(scope): short description

Longer explanation if needed

Examples:
- feat(quantum): add parallel algorithm testing
- fix(container): resolve timeout in isolation mode
- docs(readme): update installation instructions
- test(security): add container escape tests
- refactor(executor): simplify fallback logic
```

**Types:** feat, fix, docs, test, refactor, perf, chore

### Testing Changes

#### Manual Testing

```bash
# 1. Test server starts
python src/standalone_mcp_server.py
# Look for: no errors, initialization messages

# 2. Test MCP protocol
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | python src/standalone_mcp_server.py

# Expected: JSON response with protocolVersion, capabilities

# 3. Test code execution
echo '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"execute_code","arguments":{"language":"python","code":"print(\"test\")"}}}' | python src/standalone_mcp_server.py

# Expected: Result with "test" in output
```

#### Integration Testing

```bash
# If tests exist:
python run_tests.py

# If creating tests:
pytest tests/
```

### Documentation Updates

**RULE:** Code changes MUST include documentation updates.

**Update These When:**

| Change Type | Update Files |
|-------------|--------------|
| New feature | README.md, GUIDE.md, DEVELOPMENT_GUIDE.md |
| API change | TECHNNICAL.md, code docstrings |
| Bug fix | UPDATES.md, comments in code |
| Installation | README.md, DEVELOPMENT_GUIDE.md |
| Configuration | All guides with examples |

---

## 5. Code Conventions

### Python Style

#### Follow These Rules

```python
# 1. Type hints for all functions
def execute_code(self, code: str, language: str,
                security_level: str = "isolation") -> ExecutionResult:
    """Execute code with type hints"""
    pass

# 2. Docstrings for classes and public methods
class PodmanCodeExecutor:
    """
    Podman-based code execution with multiple security levels

    Provides enterprise-grade containerization for Claude-Jester
    """

    def execute_code(self, code: str, language: str) -> ExecutionResult:
        """
        Execute code with Podman containerization

        Args:
            code: Source code to execute
            language: Programming language (python, javascript, bash)

        Returns:
            ExecutionResult with output, timing, and metadata
        """
        pass

# 3. Use dataclasses for data structures
from dataclasses import dataclass

@dataclass
class ExecutionResult:
    success: bool
    output: str
    error: str

# 4. Async/await for I/O operations
async def execute_code(self, code: str) -> ExecutionResult:
    process = await asyncio.create_subprocess_exec(...)
    stdout, stderr = await process.communicate()
    return result

# 5. Logging, not print statements
import logging
logger = logging.getLogger(__name__)

logger.info("Server starting")
logger.debug(f"Executing: {code}")
logger.error(f"Failed: {error}")
logger.warning("Podman not found")

# 6. Error handling with context
try:
    result = await self._execute_isolated(code, language)
except asyncio.TimeoutError:
    logger.error("Execution timeout")
    return ExecutionResult(success=False, error="Timeout")
except Exception as e:
    logger.error(f"Unexpected error: {e}")
    return ExecutionResult(success=False, error=str(e))
```

#### Naming Conventions

```python
# Classes: PascalCase
class PodmanCodeExecutor:
    pass

# Functions/methods: snake_case
def execute_code(self, code: str):
    pass

# Private methods: _leading_underscore
def _execute_isolated(self, code: str):
    pass

# Constants: UPPER_CASE
MEMORY_LIMIT = "128m"
DEFAULT_TIMEOUT = 30

# Variables: snake_case
container_name = "claude-jester"
execution_time = 0.5
```

### File Organization

```python
# 1. Imports grouped and sorted
# Standard library
import json
import sys
import os
from typing import Dict, List, Optional

# Third party
import asyncio

# Local
from .utils import helper_function

# 2. Module-level constants
DEFAULT_CONFIG = {
    "timeout": 30,
    "memory_limit": "128m"
}

# 3. Helper functions
def _get_file_extension(language: str) -> str:
    """Helper function"""
    pass

# 4. Classes
class MainClass:
    pass

# 5. Main execution
if __name__ == "__main__":
    main()
```

---

## 6. Architecture Patterns

### Design Patterns Used

#### 1. **Graceful Degradation**

```python
# Pattern: Try advanced feature, fall back if unavailable
async def execute_code(self, code: str, language: str):
    if not self.podman_available:
        # Gracefully fall back to subprocess
        return await self._fallback_execution(code, language)

    try:
        return await self._execute_isolated(code, language)
    except Exception as e:
        logger.warning(f"Container failed, using fallback: {e}")
        return await self._fallback_execution(code, language)
```

**Use This Pattern For:**
- Optional features (Podman, inspector, etc.)
- External dependencies
- Network operations

#### 2. **Strategy Pattern** (Security Levels)

```python
# Pattern: Multiple execution strategies
async def execute_code(self, security_level: str):
    if security_level == "isolation":
        return await self._execute_isolated()
    elif security_level == "persistent":
        return await self._execute_persistent()
    elif security_level == "development":
        return await self._execute_development()
```

**Use This Pattern For:**
- Multiple execution modes
- Configurable behavior
- User preferences

#### 3. **Result Object Pattern**

```python
# Pattern: Return rich result objects, not tuples
@dataclass
class ExecutionResult:
    success: bool
    output: str
    error: str
    execution_time: float
    # ... metadata

# Good
result = await execute_code(code)
if result.success:
    print(result.output)

# Bad (don't do this)
success, output, error = execute_code(code)
```

#### 4. **Command Pattern** (Slash Commands)

```python
# Pattern: Commands as objects with handlers
@dataclass
class SlashCommand:
    name: str
    handler: Callable
    usage: str

# Registration
commands = {
    "/help": SlashCommand("help", self._handle_help, "/help [command]"),
    "/run": SlashCommand("run", self._handle_run, "/run <lang> <code>")
}
```

### Architectural Principles

#### Separation of Concerns

```
MCP Protocol Layer (EnhancedMCPServer)
    ↓ JSON-RPC handling
Execution Layer (PodmanCodeExecutor)
    ↓ Code execution
Container Layer (Podman)
    ↓ Isolation
```

**Each layer should:**
- Have single responsibility
- Not know details of other layers
- Communicate through interfaces

#### Configuration Over Code

```python
# Good: Configurable
config = {
    "timeout": 30,
    "memory_limit": "128m"
}

# Bad: Hardcoded
timeout = 30  # What if user wants different timeout?
```

---

## 7. Testing Strategy

### Test Pyramid

```
        /\
       /  \      E2E Tests (Few)
      /────\     - Full MCP workflow
     /      \    - Container lifecycle
    /────────\   Integration Tests (Some)
   /          \  - MCP protocol
  /────────────\ - Command parsing
 /              \ Unit Tests (Many)
/______________\ - Individual functions
                 - Data structures
```

### What to Test

#### Unit Tests

```python
# Test individual functions
def test_get_file_extension():
    assert _get_file_extension("python") == ".py"
    assert _get_file_extension("javascript") == ".js"

def test_execution_result_creation():
    result = ExecutionResult(
        success=True,
        output="test",
        error="",
        execution_time=0.5,
        memory_usage=10
    )
    assert result.success == True
```

#### Integration Tests

```python
# Test component interactions
@pytest.mark.asyncio
async def test_code_execution():
    executor = PodmanCodeExecutor()
    result = await executor.execute_code(
        "print('test')",
        "python",
        "isolation"
    )
    assert result.success
    assert "test" in result.output

@pytest.mark.asyncio
async def test_mcp_protocol():
    server = EnhancedMCPServer()
    response = await server.handle_initialize({})
    assert "protocolVersion" in response["result"]
```

#### E2E Tests

```bash
# Test full workflow
test_mcp_execute_python:
    1. Start server
    2. Send initialize request
    3. Send tools/list request
    4. Send execute_code request
    5. Verify response format
    6. Verify code executed
    7. Check timing metadata
```

### Test Files to Create

```
tests/
├── __init__.py
├── conftest.py                 # Pytest configuration
├── test_mcp_protocol.py        # MCP compliance tests
├── test_execution.py           # Code execution tests
├── test_containers.py          # Container tests (requires Podman)
├── test_slash_commands.py      # Command parsing tests
├── test_security.py            # Security analysis tests
└── test_integration.py         # Integration tests
```

### Testing Checklist

When making changes:

- [ ] Unit tests for new functions
- [ ] Integration tests for new features
- [ ] Update existing tests if behavior changed
- [ ] Test error cases, not just happy path
- [ ] Test with and without Podman
- [ ] Test all supported languages
- [ ] Verify documentation examples work

---

## 8. Documentation Standards

### Docstring Format

```python
def execute_code(self, code: str, language: str,
                security_level: str = "isolation") -> ExecutionResult:
    """
    Execute code with Podman containerization

    Provides secure code execution with multiple security levels.
    Falls back to subprocess execution if Podman unavailable.

    Args:
        code: Source code to execute
        language: Programming language (python, javascript, bash, rust, go)
        security_level: Security mode - isolation (max), persistent (session),
                       or development (permissive)

    Returns:
        ExecutionResult containing:
            - success: Whether execution succeeded
            - output: Standard output from code
            - error: Error messages if any
            - execution_time: Time in seconds
            - memory_usage: Memory in MB
            - container_id: Container identifier if used
            - security_level: Applied security level
            - method: Execution method (podman or subprocess)

    Raises:
        ValueError: If language not supported
        TimeoutError: If execution exceeds timeout

    Examples:
        >>> executor = PodmanCodeExecutor()
        >>> result = await executor.execute_code("print('hello')", "python")
        >>> print(result.output)
        hello

        >>> # With specific security level
        >>> result = await executor.execute_code(
        ...     "console.log('test')",
        ...     "javascript",
        ...     security_level="development"
        ... )

    Note:
        First execution may be slower due to container image download.
        Subsequent executions use cached images.

    See Also:
        - _execute_isolated(): Maximum security implementation
        - _execute_persistent(): Session container implementation
        - _fallback_execution(): Non-container fallback
    """
```

### Markdown Documentation

#### Structure

```markdown
# Title

Brief introduction (1-2 paragraphs)

## Section 1

Content with examples

### Subsection

More specific content

## Section 2

...
```

#### Code Examples

````markdown
Show input and output:

```python
# Example code
result = execute_code("print('test')")
```

**Output:**
```
test
```

Show shell commands:

```bash
$ python server.py
Server starting...
```
````

#### Tables

```markdown
| Feature | Status | Notes |
|---------|--------|-------|
| Python  | ✅ Working | Fully tested |
| Podman  | ⚠️ Optional | Requires installation |
```

### Documentation Updates

**When adding a feature:**

1. **Update README.md**
   - Add to features list
   - Add example usage
   - Update quick start if needed

2. **Update GUIDE.md**
   - Add user-facing tutorial
   - Include troubleshooting
   - Add FAQ entry

3. **Update DEVELOPMENT_GUIDE.md**
   - Add developer documentation
   - Include architecture details
   - Add testing section

4. **Update TECHNNICAL.md**
   - Add API documentation
   - Include technical specs
   - Add configuration options

5. **Update UPDATES.md**
   - Note what was added
   - Update completion status
   - Add to changelog

---

## 9. Common Tasks

### Task 1: Add Support for New Language

**Steps:**

```python
# 1. Add base image to PodmanCodeExecutor._initialize_base_images()
def _initialize_base_images(self) -> Dict[str, str]:
    return {
        # ... existing
        "ruby": "docker.io/ruby:3.2-alpine",  # Add this
    }

# 2. Add file extension mapping
def _get_file_extension(self, language: str) -> str:
    extensions = {
        # ... existing
        "ruby": ".rb",  # Add this
    }
    return extensions.get(language, ".txt")

# 3. Add execution command
def _get_execution_command(self, language: str, file_path: str) -> List[str]:
    commands = {
        # ... existing
        "ruby": ["ruby", file_path],  # Add this
    }
    return commands.get(language, ["cat", file_path])

# 4. Update tool schema in handle_list_tools()
"enum": ["python", "javascript", "bash", "ruby"]  # Add ruby

# 5. Test
result = await executor.execute_code("puts 'Hello'", "ruby")
assert "Hello" in result.output

# 6. Document
# Update README.md, GUIDE.md with Ruby examples
```

### Task 2: Add New Slash Command

**Steps:**

```python
# 1. Create handler in IntegratedSlashCommands
async def _handle_my_command(self, args: List[str], full_command: str) -> str:
    """
    Handle /my_command

    Args:
        args: Command arguments split by whitespace
        full_command: Original full command string

    Returns:
        Formatted response string
    """
    # Implementation
    return "Command result"

# 2. Register command in _register_commands()
SlashCommand(
    name="my_command",
    description="Does something useful",
    category=CommandCategory.EXECUTION,  # or appropriate category
    usage="/my_command <arg1> <arg2>",
    examples=[
        "/my_command example1",
        "/my_command example2"
    ],
    handler=self._handle_my_command,
    aliases=["mc", "myc"]  # Optional shortcuts
)

# 3. Update help text
# The help command will auto-discover it

# 4. Test
response = await slash_commands.process_command("/my_command test")
assert "expected" in response

# 5. Document
# Add to README.md slash commands table
# Add example to GUIDE.md
```

### Task 3: Fix Bug in Container Execution

**Steps:**

```python
# 1. Reproduce the bug
# Write a test that fails
@pytest.mark.asyncio
async def test_bug_reproduction():
    result = await executor.execute_code(buggy_code, "python")
    # This should pass but fails
    assert result.success

# 2. Add logging
logger.debug(f"Container command: {podman_cmd}")
logger.debug(f"Execution result: {result}")

# 3. Fix the issue
# Make code changes

# 4. Verify test passes
pytest tests/test_bug.py

# 5. Add regression test
# Keep the test to prevent future regressions

# 6. Document
# Update UPDATES.md with bug fix
# Add to troubleshooting if common issue
```

### Task 4: Create Missing Utility Script

**Example: Creating check_health.py**

```python
#!/usr/bin/env python3
"""
Health check utility for Jester MCP
Verifies system requirements and configuration
"""
import sys
import subprocess
from pathlib import Path

def check_python_version():
    """Check Python version >= 3.7"""
    version = sys.version_info
    if version.major >= 3 and version.minor >= 7:
        print(f"✅ Python {version.major}.{version.minor}.{version.micro}")
        return True
    else:
        print(f"❌ Python {version.major}.{version.minor}.{version.micro} (need 3.7+)")
        return False

def check_server_file():
    """Check standalone_mcp_server.py exists"""
    server_file = Path("src/standalone_mcp_server.py")
    if server_file.exists():
        print(f"✅ {server_file}")
        return True
    else:
        print(f"❌ {server_file} not found")
        return False

def check_podman():
    """Check if Podman available (optional)"""
    try:
        result = subprocess.run(
            ["podman", "--version"],
            capture_output=True,
            text=True,
            timeout=5
        )
        if result.returncode == 0:
            print(f"✅ Podman: {result.stdout.strip()}")
            return True
        else:
            print("⚠️  Podman not available (optional)")
            return False
    except (FileNotFoundError, subprocess.TimeoutExpired):
        print("⚠️  Podman not available (optional)")
        return False

def main():
    print("🏥 Jester MCP Health Check\n")

    checks = [
        ("Python Version", check_python_version()),
        ("Server File", check_server_file()),
        ("Podman (optional)", check_podman())
    ]

    required_passed = all(result for name, result in checks[:2])

    print("\n" + "="*40)
    if required_passed:
        print("🎉 Health check passed! Ready to develop.")
        return 0
    else:
        print("❌ Health check failed. Fix issues above.")
        return 1

if __name__ == "__main__":
    sys.exit(main())
```

**Then:**
- Test it: `python check_health.py`
- Document it: Add to DEVELOPMENT_GUIDE.md
- Commit it: `git commit -m "feat(utils): add health check script"`

---

## 10. Troubleshooting

### Common Issues

#### Issue: Server Won't Start

**Symptoms:**
```
Traceback (most recent call last):
  File "server.py", line 10
    SyntaxError: ...
```

**Diagnosis:**
```bash
# Check Python version
python --version  # Must be 3.7+

# Check for syntax errors
python -m py_compile src/standalone_mcp_server.py

# Check imports
python -c "import json, sys, asyncio"
```

**Solutions:**
- Update Python to 3.7+
- Fix syntax errors
- Check file encoding (should be UTF-8)

#### Issue: Podman Commands Fail

**Symptoms:**
```
WARNING: Podman not found - using fallback execution
```

**Diagnosis:**
```bash
# Check if Podman installed
which podman
podman --version

# Check if Podman working
podman run --rm alpine echo "test"
```

**Solutions:**
```bash
# Install Podman (macOS)
brew install podman

# Install Podman (Ubuntu/Debian)
sudo apt-get install podman

# Initialize rootless Podman
podman system reset --force
```

#### Issue: Tests Won't Run

**Symptoms:**
```
ModuleNotFoundError: No module named 'pytest'
```

**Diagnosis:**
```bash
# Check if pytest installed
python -m pytest --version
```

**Solutions:**
```bash
# Install development dependencies
pip install pytest pytest-asyncio

# Or create requirements-dev.txt:
cat > requirements-dev.txt << EOF
pytest>=7.0.0
pytest-asyncio>=0.21.0
pyyaml>=6.0
EOF

pip install -r requirements-dev.txt
```

#### Issue: Documentation References Don't Exist

**Symptoms:**
- README mentions files that don't exist
- Examples don't work

**Diagnosis:**
```bash
# Check what actually exists
ls -la
ls -la src/

# Compare with documentation
grep -r "dev_server.py" *.md
```

**Solutions:**
- Create the missing files (see Task 4)
- Or update documentation to match reality
- Use UPDATES.md to track what's missing

### Debugging Techniques

#### Enable Debug Logging

```python
# In standalone_mcp_server.py
logging.basicConfig(
    level=logging.DEBUG,  # Change from INFO
    format='%(asctime)s [%(levelname)s] %(message)s',
    stream=sys.stderr
)
```

#### Test MCP Protocol Manually

```bash
# Test initialize
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | python src/standalone_mcp_server.py | jq

# Test tools/list
echo '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}' | python src/standalone_mcp_server.py | jq

# Test execute_code
echo '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"execute_code","arguments":{"language":"python","code":"print(2+2)"}}}' | python src/standalone_mcp_server.py | jq
```

#### Trace Container Execution

```python
# Add detailed logging
logger.debug(f"Building podman command")
logger.debug(f"Command: {' '.join(podman_cmd)}")
logger.debug(f"Code length: {len(code)} bytes")

# Run and capture
stdout, stderr = await process.communicate()
logger.debug(f"Stdout: {stdout[:200]}")  # First 200 chars
logger.debug(f"Stderr: {stderr[:200]}")
logger.debug(f"Return code: {process.returncode}")
```

---

## 11. Best Practices

### Code Quality

#### DO ✅

```python
# Clear, typed function signatures
async def execute_code(self, code: str, language: str) -> ExecutionResult:
    """Clear docstring"""
    pass

# Descriptive variable names
container_name = f"claude-jester-{uuid.uuid4().hex[:8]}"
execution_start_time = time.time()

# Handle errors explicitly
try:
    result = await self._execute_isolated(code, language)
except asyncio.TimeoutError:
    logger.error("Execution timeout")
    return self._timeout_result()
except Exception as e:
    logger.error(f"Unexpected error: {e}")
    return self._error_result(str(e))

# Use constants
MEMORY_LIMIT = "128m"
DEFAULT_TIMEOUT = 30

# Log important events
logger.info("Server initialized")
logger.debug(f"Executing {language} code")
```

#### DON'T ❌

```python
# Unclear signatures
def exec(c, l):  # What are c and l?
    pass

# Single-letter variables (except loops)
r = execute_code(c)  # What is r?

# Bare except
try:
    do_something()
except:  # Catches everything, even KeyboardInterrupt!
    pass

# Magic numbers
timeout = 30  # Why 30? Make it a named constant

# Silent failures
result = execute_code(code)
# What if it failed? Check result.success!
```

### Security

#### DO ✅

```python
# Validate inputs
def execute_code(self, code: str, language: str):
    if language not in self.base_images:
        raise ValueError(f"Unsupported language: {language}")

    if len(code) > 1000000:  # 1MB limit
        raise ValueError("Code too large")

# Use parameterized commands
podman_cmd = [
    "podman", "run",
    "--memory", self.config["memory_limit"],  # Not f-string!
    "--cpus", str(self.config["cpu_limit"]),
    image_name
]

# Drop privileges
"--user", "nobody",
"--cap-drop", "ALL"

# Limit resources
"--memory", "128m",
"--cpus", "0.5"
```

#### DON'T ❌

```python
# Command injection vulnerability
cmd = f"podman run {user_input}"  # NEVER!
os.system(cmd)  # DANGEROUS!

# Running as root
# Don't do this - always use --user nobody

# No resource limits
# Always set memory and CPU limits

# Trusting user input
code = user_input  # At least validate it!
```

### Performance

#### DO ✅

```python
# Reuse containers when possible
if security_level == "persistent":
    return await self._execute_persistent()  # Reuses container

# Async for I/O
async def execute_code(self):
    process = await asyncio.create_subprocess_exec(...)
    stdout, stderr = await process.communicate()

# Lazy loading
def get_executor(self):
    if not hasattr(self, '_executor'):
        self._executor = PodmanCodeExecutor()
    return self._executor
```

#### DON'T ❌

```python
# Creating new container every time when not needed
# (isolation mode is correct, but not for session work)

# Blocking I/O in async function
def execute_code(self):  # Should be async!
    result = subprocess.run(...)  # Blocks event loop!

# Loading everything upfront
def __init__(self):
    self.all_images = pull_all_images()  # Slow startup!
```

### Documentation

#### DO ✅

```python
# Document WHY, not just WHAT
def _execute_isolated(self, code: str):
    """
    Execute in ephemeral container for maximum security.

    We use --rm to ensure container is destroyed after execution,
    preventing any state persistence that could be exploited.
    Network is disabled with --network none to prevent data exfiltration.
    """

# Keep docs close to code
class PodmanCodeExecutor:
    """See TECHNICAL.md section 4.2 for architecture details"""

# Update docs when code changes
# If you change behavior, update the docstring!
```

#### DON'T ❌

```python
# Obvious comments
i = i + 1  # Increment i

# Outdated docs
def execute_code(self, mode: str):  # Parameter removed but doc not updated
    """
    Args:
        mode: Security mode (OUTDATED - parameter removed!)
    """

# Docs far from code
# See wiki page... (link broken, content outdated)
```

---

## 12. Important Gotchas

### Critical Things to Know

#### 1. Server Must Be Standalone

**GOTCHA:** The main server has NO external dependencies!

```python
# ✅ Good - stdlib only
import json
import asyncio
import subprocess

# ❌ Bad - requires pip install
import requests  # DON'T ADD TO standalone_mcp_server.py
import yaml      # DON'T ADD TO standalone_mcp_server.py
```

**Why:** The server must work out-of-the-box for users without pip installs.

**Solution:** Put optional features in separate files (mcp_inspector.py, etc.)

#### 2. Podman May Not Be Available

**GOTCHA:** Always check `self.podman_available` before using container features!

```python
# ✅ Good - checks first
if not self.podman_available:
    return await self._fallback_execution(code, language)

# ❌ Bad - assumes Podman exists
result = subprocess.run(["podman", "run", ...])  # Crashes if no Podman!
```

**Why:** Users may not have Podman installed.

**Solution:** Use graceful fallback pattern everywhere.

#### 3. Async Context Required

**GOTCHA:** Code execution methods are async!

```python
# ✅ Good - await the result
result = await executor.execute_code(code, "python")

# ❌ Bad - gets coroutine object, not result
result = executor.execute_code(code, "python")  # Returns coroutine!
```

**Why:** Container operations are I/O bound, need async/await.

**Solution:** Make calling functions async too, or use `asyncio.run()`.

#### 4. MCP Protocol Is Stateless

**GOTCHA:** Each request is independent!

```python
# ❌ Bad - assumes previous request
def handle_execute(self, params):
    # Assumes we saw initialize request
    # But MCP doesn't guarantee order!

# ✅ Good - each request standalone
def handle_execute(self, params):
    # Validate params are complete
    if "language" not in params["arguments"]:
        return error_response("Missing language")
```

**Why:** MCP protocol doesn't maintain request state.

**Solution:** Each request handler must be self-contained.

#### 5. File Paths in Installer Are Wrong

**GOTCHA:** `one_click_installer.py` has incorrect GitHub URLs!

```python
# ❌ Current - path doesn't exist
GITHUB_RAW_BASE = "https://raw.githubusercontent.com/mstanton/jester-mcp/main/inspector"

# ✅ Should be (after fixing)
GITHUB_RAW_BASE = "https://raw.githubusercontent.com/USERNAME/jester-mcp/main/src"
```

**Why:** Files are in `src/` not `inspector/`, repo may have different owner.

**Solution:** Update paths when you know the correct repository URL.

#### 6. Missing Files Are Referenced

**GOTCHA:** Documentation mentions files that don't exist!

**Missing Files:**
- `dev_server.py`
- `run_tests.py`
- `check_health.py`
- `quick_start.py`
- `requirements.txt`
- `tests/*`

**Why:** Documentation was written aspirationally.

**Solution:** Either create the files or update docs to remove references.

#### 7. First Container Run Is Slow

**GOTCHA:** Container image pull can take minutes!

```python
# First run: 30-120 seconds (downloading image)
result = await executor.execute_code("print('test')", "python")

# Second run: <1 second (image cached)
result = await executor.execute_code("print('test')", "python")
```

**Why:** Podman downloads base images on first use.

**Solution:**
- Document this behavior
- Consider pre-pulling images: `podman pull python:3.11-alpine`
- Use persistent mode for multiple executions

#### 8. Container Cleanup Is Important

**GOTCHA:** Failed containers may not cleanup!

```python
# If timeout or error, container may still exist
try:
    result = await self._execute_isolated(code, language)
except Exception:
    # Need to cleanup container!
    await self._kill_container(container_name)
```

**Why:** Podman leaves containers if process crashes.

**Solution:** Always cleanup in finally blocks or error handlers.

#### 9. Cross-Platform Path Issues

**GOTCHA:** File paths differ across OS!

```python
# ❌ Bad - assumes Unix paths
config_path = "~/.config/claude/config.json"

# ✅ Good - uses Path
from pathlib import Path
config_path = Path.home() / ".config" / "claude" / "config.json"
```

**Why:** Windows uses different path separators and conventions.

**Solution:** Always use `pathlib.Path` for file paths.

#### 10. Quantum Debugging May Be Aspirational

**GOTCHA:** "Quantum debugging" code exists but may not be fully implemented!

**Evidence:**
- Code framework exists
- No tests verify it works
- No real benchmark results
- Claims are impressive but unverified

**Why:** Feature was designed but not fully implemented.

**Solution:**
- Test it before claiming it works
- Create real benchmarks
- Document actual capabilities honestly

---

## Quick Reference

### Essential Commands

```bash
# Start server
python src/standalone_mcp_server.py

# Test MCP protocol
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{}}' | python src/standalone_mcp_server.py

# Run tests (when they exist)
pytest tests/

# Check health (when it exists)
python check_health.py

# Commit changes
git add <files>
git commit -m "type(scope): description"
git push
```

### Key Files

| File | Purpose | Edit When |
|------|---------|-----------|
| `src/standalone_mcp_server.py` | Core server | Adding features, fixing bugs |
| `README.md` | User docs | Adding features, changing install |
| `DEVELOPMENT_GUIDE.md` | Dev docs | Adding dev features, architecture |
| `UPDATES.md` | Status | Weekly or major changes |
| `CLAUDE.md` | This file | Conventions change |

### Contact Points

```python
# Main classes to understand
EnhancedMCPServer          # MCP protocol handler
PodmanCodeExecutor         # Code execution engine
IntegratedSlashCommands    # Command system

# Key methods
handle_call_tool()         # Entry point for tool calls
execute_code()             # Main execution method
process_command()          # Slash command router
```

---

## Conclusion

### Remember

1. **Read UPDATES.md first** - Know current state
2. **Test before claiming** - Verify functionality
3. **Document changes** - Update all affected docs
4. **Follow conventions** - Consistency matters
5. **Security first** - Never compromise isolation
6. **Fail gracefully** - Always have fallbacks
7. **Be honest** - Don't overstate capabilities

### When in Doubt

1. Check existing code patterns
2. Read relevant documentation
3. Test thoroughly
4. Ask for clarification in comments/docs

### Success Criteria

Your contribution is good if:
- [ ] Code follows conventions
- [ ] Tests pass (or are added)
- [ ] Documentation updated
- [ ] No security regressions
- [ ] Works with and without Podman
- [ ] Error handling is robust

---

**Document Version:** 1.0
**Last Updated:** November 16, 2025
**Maintained By:** Repository maintainers
**For Questions:** See DEVELOPMENT_GUIDE.md or UPDATES.md
