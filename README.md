# Xtend Template Generator Agent

**Copyright (c) 2026 Qorix**

This repository contains a custom VS Code Copilot agent for automatically generating Eclipse Xtend template files (.xtend) from static AUTOSAR C/H source files.

## Purpose

Automates the creation of code generation templates for AUTOSAR OS modules, following established patterns and best practices. Eliminates manual template creation effort and ensures consistency across modules.

## Agent Location

```
.github/agents/xtend-generator.agent.md
```

## Prerequisites

- VS Code with GitHub Copilot installed
- Eclipse Xtend development environment (for the target project)
- Access to static AUTOSAR source files (.c/.h)
- Target project with existing Xtend template infrastructure

## How to Use

### 1. Open VS Code in This Repository

Open this folder as a workspace in VS Code. The agent will be automatically discovered by GitHub Copilot.

### 2. Invoke the Agent

In the GitHub Copilot Chat panel, type:

```
@xtend-generator Generate templates for Os_Isr module
```

Or simply:

```
@xtend-generator
```

### 3. Provide Required Inputs

The agent will ask for **3 mandatory inputs**:

#### Input 1: Static Source Directory
Absolute path to directory containing .c files

**Example:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\src\
```

#### Input 2: Static Header Directory  
Absolute path to directory containing .h files

**Example:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\inc\
```

#### Input 3: Target Generation Locations
Two paths required:
- **Xtend output directory**: Where .xtend templates will be created
- **Generator file**: Path to main generator file (Generateostc375tp.xtend)

**Example:**
```
Output: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\osstandardapis\

Generator: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\ostc375tp\Generateostc375tp.xtend
```

### 4. Agent Workflow

Once all inputs are provided, the agent will:

1. **Analyze** source files (Os_ModuleName.c and Os_ModuleName.h)
2. **Extract** content structure (functions, macros, types, etc.)
3. **Generate** Xtend templates:
   - `Os_ModuleName_H.xtend` (header template)
   - `Os_ModuleName_C.xtend` (source template)
4. **Integrate** templates into main generator file:
   - Add import statements
   - Add invocation blocks
5. **Verify** compilation and completeness
6. **Report** success with file locations

### 5. Review Generated Files

The agent creates:
- `Os_ModuleName_H.xtend` - Extends Cfg_H_Template<Os>
- `Os_ModuleName_C.xtend` - Extends Cfg_C_Template<Os>

Both files follow established patterns and include complete content from source files.

## Agent Capabilities

### What It Does:
✅ Analyzes static C/H source files  
✅ Generates complete Xtend template files (_H.xtend and _C.xtend)  
✅ Captures ALL content (no abbreviations or placeholders)  
✅ Follows established patterns (Cfg_H_Template, Cfg_C_Template)  
✅ Updates main generator file with imports and invocations  
✅ Verifies compilation and syntax  
✅ Handles complex content (macros, inline functions, structs, enums)  
✅ Preserves MISRA violations and pragmas  
✅ Maintains conditional compilation blocks  
✅ Supports batch processing (multiple modules)  

### What It Ensures:
✅ Complete function implementations (never abbreviated)  
✅ Correct macro syntax (single backslash for continuation)  
✅ Helper methods properly invoked from lifecycle methods  
✅ Header guards included for all _H.xtend files  
✅ Proper package naming (osstandardapis vs oscommon)  
✅ Pattern consistency with existing templates  

## Example Session

```
User: @xtend-generator generate templates for Os_Peripheral

Agent: I need 3 inputs to generate Xtend templates:

       1. Static source directory (.c files): ?
       2. Static header directory (.h files): ?
       3. Target output directory and generator file: ?

User: 1. D:\AutoSar\oscommon\ssc\src\
      2. D:\AutoSar\oscommon\ssc\inc\
      3. Output: D:\AutoSar\ostc375tp\codegen\oscommon\
         Generator: D:\AutoSar\ostc375tp\codegen\ostc375tp\Generateostc375tp.xtend

Agent: ✅ Input validation passed
       ✅ Module Analysis Complete:
          - Source: Os_Peripheral.c (456 lines)
          - Header: Os_Peripheral.h (123 lines)
          - Functions identified: 8
       
       ✅ Template Generation Complete:
          - Created: Os_Peripheral_H.xtend
          - Created: Os_Peripheral_C.xtend
          - No compilation errors
       
       ✅ Integration Complete:
          - Updated: Generateostc375tp.xtend
          - Added imports and invocations
          - Verification: PASSED
       
       All templates generated successfully!
```

## Supported Modules

The agent works with any AUTOSAR OS module, including:

- **Standard APIs**: Task, Alarm, Counter, Event, Error, Kernel, Stack, Version, Isr
- **Common/Platform**: Resource, IOC, Application, Peripheral, SpinLock, TimerProtection, SchedTable
- **Core Headers**: Os.h, Os_Definition.h, Os_Types.h

## Technical Details

### Template Patterns

**Header Templates (_H.xtend)**:
- Extend `Cfg_H_Template<Os>`
- Override methods: writeFileHeader, writeIncludeSection, writeCommonPublishedInformation, writeGlobalDataTypes, writeFunctionPrototypes, writeEndOfFile
- Include complete header guards
- Capture all macros, typedefs, structs, enums, function prototypes, inline functions

**Source Templates (_C.xtend)**:
- Extend `Cfg_C_Template<Os>`
- Override methods: writeFileHeader, writeIncludeSection, writeGlobalDataDefinitions, writeSubProgramBodies, writeEndOfFile
- Capture complete function implementations (no abbreviations)
- Preserve all static variables and helper functions

### Package Naming
- `com.qorix.qdc.bsw.ostc375tp.codegen.osstandardapis` - Standard APIs
- `com.qorix.qdc.bsw.ostc375tp.codegen.oscommon` - Common/Platform modules

### Critical Patterns Learned
1. Helper methods must be explicitly called from override methods
2. Macro line continuations use single backslash `\` not double `\\`
3. Function bodies must be fully expanded (never use placeholders)
4. Inline functions called from writeGlobalDataTypes()
5. Version info called from writeCommonPublishedInformation()

## Batch Processing

Generate multiple modules in one session:

```
@xtend-generator Generate templates for Os_Isr, Os_Protection, Os_Multicore
```

The agent processes each module sequentially, then updates the generator file once with all imports/invocations.

## Error Handling

The agent handles common issues:
- **Missing content**: Re-reads and captures complete implementations
- **Compilation errors**: Fixes syntax issues (backslashes, quotes, brackets)
- **Missing method calls**: Ensures helper methods are invoked properly
- **Wrong packages**: Cross-references similar modules for correct package name

## Verification

After generation, the agent verifies:
- No compilation errors in .xtend files
- No syntax errors in generator file
- Complete content capture (compares line counts)
- All patterns match existing templates
- Imports and invocations properly added

## Repository Structure

```
Static_To_Generate_File_Agent/
├── .github/
│   └── agents/
│       └── xtend-generator.agent.md  # The custom agent
└── README.md                          # This file
```

## Usage Notes

- **No Git/GitHub Required**: The `.github` folder is just a local naming convention used by VS Code Copilot
- **Works Offline**: Agent operates entirely locally on your machine
- **Reusable**: Can be used across different AUTOSAR projects
- **Extensible**: Modify the agent file to adapt patterns for other module types

## Sharing the Agent

To share this agent with another user:

1. Copy the entire `Static_To_Generate_File_Agent` folder
2. Open the folder in VS Code
3. The agent will be automatically discovered
4. Invoke with `@xtend-generator` in Copilot Chat

## Support

For issues or questions about the agent, refer to:
- Agent file: `.github/agents/xtend-generator.agent.md`
- VS Code Copilot documentation: [Custom Agents](https://code.visualstudio.com/docs/copilot/customization/custom-agents)

---

**Version**: 1.0  
**Created**: April 2026  
**License**: Copyright (c) Qorix - Internal Use Only
