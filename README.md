# Full Source Code Dump (PowerShell)

## Script

```powershell
$ts=Get-Date -Format "yyyy-MM-dd_HH-mm-ss"; Get-ChildItem -Recurse -File | Where-Object {$_.Extension -in '.bat','.c','.cc','.cfg','.cmd','.conf','.cpp','.cs','.cjs','.cxx','.env','.go','.h','.hpp','.html','.ini','.java','.js','.json','.kt','.mjs','.md','.markdown','.php','.pl','.ps1','.psm1','.py','.rb','.rs','.rst','.sh','.swift','.toml','.ts','.xml','.yaml','.yml'} | ForEach-Object {"`n===== $($_.FullName) ====="; try { Get-Content $_.FullName -Raw -Encoding UTF8 } catch {}} | Out-File ".\full_src_dump_$ts.txt" -Encoding UTF8
```

## Overview

This PowerShell script recursively scans the current working directory and its subdirectories, collects the contents of supported source code and configuration files, and combines everything into a single timestamped text file.

Each file's contents are preceded by a header containing its full path, making it easier to identify, navigate, and understand the collected source code.

The resulting file provides a convenient way to share an entire codebase with AI models for analysis, debugging, documentation, code reviews, and development assistance.

## Why Provide the Full Source Code to AI Models?

AI models are significantly more useful when they can analyze an entire project rather than isolated code snippets.

When troubleshooting or improving software, the cause of a problem is often distributed across multiple files. A function might depend on another module, a configuration setting, a shared class, or an external interface.

Providing the full source code gives an AI model a broader understanding of the project and its internal relationships.

### 1. Better Understanding of the Project

Instead of explaining every file individually, you can provide the generated source dump as a single reference.

The AI can examine:

- Project structure and organization.
- Relationships between source files.
- Dependencies between modules and components.
- Shared functions, classes, and interfaces.
- Configuration and application settings.
- Existing implementation patterns and conventions.

This reduces the need to repeatedly explain how different parts of the project work.

### 2. More Effective Debugging

Many software problems cannot be understood by looking at a single function or file.

With the complete source code available, an AI model can investigate potential problems across multiple components.

Examples include:

- Finding functions that call other functions incorrectly.
- Identifying inconsistent interfaces between modules.
- Detecting missing or incorrect configuration values.
- Finding duplicated or conflicting implementations.
- Tracing how data moves through the application.
- Investigating errors caused by interactions between different files.

### 3. Improved Code Reviews

An AI model can review the project as a whole rather than evaluating individual snippets without context.

It can help identify:

- Potential bugs and logical errors.
- Code duplication.
- Unnecessary complexity.
- Inconsistent coding conventions.
- Potential security vulnerabilities.
- Maintainability problems.
- Opportunities for optimization.

### 4. Easier Refactoring and Development

When modifying an existing application, understanding the surrounding implementation is essential.

Providing the complete source code allows AI models to suggest changes that take existing dependencies and architectural decisions into account.

Useful tasks include:

- Refactoring existing functions and classes.
- Improving application architecture.
- Adding new features.
- Migrating between programming languages or frameworks.
- Updating outdated implementations.
- Improving performance.
- Finding opportunities to simplify the codebase.

### 5. Automatic Documentation

An AI model can use the source dump to generate documentation based on the actual implementation.

For example:

- README files.
- Technical documentation.
- API documentation.
- Architecture descriptions.
- Function and class explanations.
- Installation instructions.
- Developer onboarding documentation.

This can save considerable time when documenting existing or poorly documented projects.

### 6. Better AI-Assisted Problem Solving

A complete source dump makes it possible to ask more meaningful questions.

For example:

```text
Analyze this entire project.

First, explain its architecture and the relationships
between its components.

Then identify potential bugs, security problems,
code duplication, and architectural weaknesses.

Do not modify anything yet. Provide a prioritized
list of findings with references to the relevant files.
```

Other useful requests include:

```text
Find the root cause of this bug across the entire project.
```

```text
Explain how data flows through this application.
```

```text
Identify unused functions, classes, and configuration options.
```

```text
Suggest architectural improvements without changing
the existing application behavior.
```

```text
Generate comprehensive project documentation
based on the supplied source code.
```

## Important Considerations When Using AI Models

Providing the full source code can substantially improve AI-assisted development, but there are some limitations.

### Context Window and Token Limits

AI models have limits on how much information they can process in a single conversation.

Large projects may exceed these limits.

For larger codebases, consider:

- Splitting the dump into smaller files.
- Providing the most relevant directories first.
- Excluding generated files and dependencies.
- Asking the AI to analyze the project in multiple stages.
- Using models or tools that support large file uploads and repository-level analysis.

### Protect Sensitive Information

Before uploading source code to an external AI service, inspect the generated dump for sensitive information.

Pay particular attention to:

- API keys.
- Passwords.
- Authentication tokens.
- Private certificates and keys.
- Database credentials.
- Personal information.
- Internal infrastructure details.

The `.env` extension is currently included in the script, so environment files deserve special attention.

Never share secrets or confidential information unless the AI service and your organization's policies explicitly permit it.

### Source Code Is Not the Entire Runtime Environment

A source dump provides valuable context, but it does not automatically include:

- Runtime state.
- Database contents.
- External services.
- Installed dependencies.
- Build artifacts.
- Environment-specific behavior.
- Logs and execution history.

For difficult problems, provide relevant error messages, logs, dependency information, and reproduction steps alongside the source dump.

### AI Suggestions Must Be Reviewed

AI-generated code and recommendations are not guaranteed to be correct.

Always review suggested changes, run appropriate tests, and verify security-sensitive modifications before applying them.

## Features

- **Recursive scanning:** Searches the current directory and all nested subdirectories.
- **File filtering:** Includes only files with explicitly supported extensions.
- **Full file contents:** Reads each matching file in its entirety.
- **UTF-8 encoding:** Reads files using UTF-8 encoding.
- **File identification:** Adds a header containing the full path before each file's contents.
- **Timestamped output:** Generates a unique output filename based on the current date and time.
- **Error handling:** Uses `try/catch` to prevent individual file-reading errors from stopping the collection process.

## Requirements

- Windows PowerShell 5.1 or PowerShell 7+.
- Permission to read the files and directories being scanned.
- Permission to write to the current working directory.

## Supported File Extensions

| Category | Extensions |
|---|---|
| Windows scripts | `.bat`, `.cmd`, `.ps1`, `.psm1` |
| C / C++ | `.c`, `.cc`, `.cpp`, `.cxx`, `.h`, `.hpp` |
| C# | `.cs` |
| Java | `.java` |
| JavaScript | `.js`, `.cjs`, `.mjs` |
| TypeScript | `.ts` |
| Python | `.py` |
| Go | `.go` |
| Rust | `.rs` |
| PHP | `.php` |
| Ruby | `.rb` |
| Perl | `.pl` |
| Kotlin | `.kt` |
| Swift | `.swift` |
| Web | `.html` |
| Data / Configuration | `.cfg`, `.conf`, `.env`, `.ini`, `.json`, `.toml`, `.xml`, `.yaml`, `.yml` |
| Documentation | `.md`, `.markdown`, `.rst` |
| Shell scripts | `.sh` |

## Usage

1. Open PowerShell.
2. Navigate to the root directory of the project you want to scan.
3. Execute the script.

```powershell
cd "C:\Path\To\Your\Project"

.\source_dump.ps1
```

Alternatively, paste the script directly into an existing PowerShell session.

## Output

The script generates a text file in the current working directory.

The filename follows this format:

```text
full_src_dump_YYYY-MM-DD_HH-mm-ss.txt
```

Example:

```text
full_src_dump_2026-11-21_09-30-45.txt
```

### Example Output Structure

```text
===== C:\MyProject\src\main.py =====

print("Hello World")


===== C:\MyProject\src\utils.py =====

def helper():
    return True


===== C:\MyProject\config\settings.json =====

{
    "debug": true
}
```

All matching files are concatenated into one text file, separated by their respective file path headers.

## Customization

### Add Supported File Extensions

Add additional extensions to the `-in` list inside the `Where-Object` filter.

For example, to include SQL and Vue files:

```powershell
'.sql','.vue'
```

### Change the Output Filename

Modify the `Out-File` destination:

```powershell
Out-File ".\my_custom_dump_$ts.txt" -Encoding UTF8
```

### Change the Scan Location

By default, the script scans the current working directory.

To scan a specific directory, replace:

```powershell
Get-ChildItem -Recurse -File
```

with:

```powershell
Get-ChildItem -Path "C:\MyProject" -Recurse -File
```

## Important Notes

- The script scans all accessible subdirectories recursively.
- There is no exclusion list for directories such as `.git`, `node_modules`, `bin`, or `obj`.
- Binary files are not explicitly detected; files are selected solely by their extensions.
- Files are read entirely into memory one at a time.
- File-reading errors are silently ignored by the current `catch` block.
- The output file is generated after the input files have been processed.
- The `.txt` output extension is not included in the supported extension list, preventing previous dump files from being collected.

## License

Use, modify, and distribute this script freely according to your project's requirements.
