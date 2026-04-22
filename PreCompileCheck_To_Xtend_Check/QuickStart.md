# Quick Start Guide

**Get started with Preprocessor to Xtend Converter in 2 minutes!**

## Prerequisites Checklist

- [ ] VS Code with GitHub Copilot Chat
- [ ] AUTOSAR BSW .xtend files in workspace (any module)
- [ ] Know your module name (OS, CAN, SPI, etc.)
- [ ] Backup of files (Git commit or copy)

## 3 Steps to Convert

### 1️⃣ Invoke Agent

Open Copilot Chat and type:
```
@PreprocessorToXtend
```

### 2️⃣ Provide Information

When prompted, give:

**Module name:**
```
OS
```
(or CAN, SPI, LIN, FLS, etc.)

**Target file(s):**
```
D:\Your\Path\To\Os_Task_C.xtend
```

**Macro definitions:**
```
D:\Your\Path\To\oscommon\Os_Cfg_H.xtend
```

### 3️⃣ Review Results

Check the output:
```
Module: OS
✅ Os_Task_C.xtend - 35 #if converted, 0 #error blocks preserved, 0 errors

Macro Mappings Used:
- OS_TASK_COUNT → OsDatabase._Db_TaskList.size
...
```

**Done!** ✨

---

## Common Commands

### Convert Single OS File
```
@PreprocessorToXtend

Module: OS
Files:
1. D:\...\Os_Alarm_C.xtend
2. D:\...\Os_Cfg_H.xtend
```

### Convert CAN Module File
```
@PreprocessorToXtend

Module: CAN
Files:
1. D:\...\Can_Irq_C.xtend
2. D:\...\Can_Cfg_H.xtend
```

### Convert Multiple Files
```
@PreprocessorToXtend

Module: OS
Files:
1. D:\...\osstandardapis\*.xtend
2. D:\...\oscommon\Os_Cfg_H.xtend
```
A1[Ask Module Name]
    A1 --> B[Scan file for #if directives]
    B --> C{Is #if followed by #error?}
    C -->|Yes| D[Skip - Preserve as-is]
    C -->|No| E[Find macro in Cfg_H.xtend]
    E --> F[Convert #if to «IF»]
    F --> G[Verify compilation]
    G --> H{More #if?}
    H -->|Yes| C
    H -->|No| I[Report: X converted, Y preserved]
    I --> J[Show discovered macro mappings]
    J --> K
```mermaid
graph TD
    A[Start] --> B[Scan file for #if directives]
    B --> C{Is #if followed by #error?}
    C -->|Yes| D[Skip - Preserve as-is]
    C -->|No| E[Find macro in Os_Cfg_H.xtend]
    E --> F[Convert #if to «IF»]
    F --> G[Verify compilation]
    G --> H{More #if?}
    H -->|Yes| C
    H -->|No| I[Report: X converted, Y preserved]
    I --> J[End]
```

---

## Key Conversions at a Glance

| C Preprocessor | Xtend Template |
|----------------|----------------|
| `#if (...)` | `«IF ...»` |

**Module-Specific Examples:**

**OS Module:**
- `OS_TASK_COUNT > 0` → `OsDatabase._Db_TaskList.size > 0`
- `OS_STATUS == OS_EXTENDED` → `module.osOS.osStatus.toString.equals("EXTENDED")`

**CAN Module:**
- `CAN_DEV_ERROR_DETECT == STD_ON` → `module.canGeneral.canDevErrorDetect`

**SPI Module:**
- `SPI_CHANNEL_COUNT` → `SpiDatabase._Db_ChannelList.size`

*Agent discovers mappings dynamically from your config files!*module.osOS.osStatus.toString.equals("EXTENDED")` |

[See full mapping in agent file]

---

## What NEVER Gets Converted

```c
// Version checks - ALWAYS PRESERVED
#if (OS_KERNEL_AR_RELEASE_MAJOR_VERSION != OS_CFG_AR_RELEASE_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Major Version"
#endif
```

**Rule:** `#if...#error...#endif` blocks stay unchanged!

---

## Troubleshooting

| Issue | Quick Fix |
|-------|-----------|
| "Macro not found" | Verify Os_Cfg_H.xtend path is correct |
| Compilation errors | Check error message, restore backup, retry |
| #if still present | Normal if it's `#if...#error...#endif` |
| Wrong function placement | Report to agent with function name |

---

## File Structure Reference

```
PreCompileCheck_To_Xtend_Check/
├── .github/
│   └── agents/
│       └── PreprocessorToXtend.agent.md  ← The agent
├── README.md                             ← Overview
├── HowToUse.md                          ← Detailed guide
├── EXAMPLES.md                          ← Conversion examples
└── QuickStart.md                        ← This file
```

---

## Before Running

✅ **Best Practice Checklist:**

1. [ ] Commit current changes to Git
2. [ ] Verify file paths are absolute (not relative)
3. [ ] Ensure Os_Cfg_H.xtend exists and is accessible
4. [ ] Start with one file to test
5. [ ] Review the EXAMPLES.md for similar cases

---

## After Conversion

✅ **Validation Steps:**

1. [ ] File compiles with 0 errors
2. [ ] Search file for `#if` - only `#error` blocks remain
3. [ ] All functions have `«IF»` BEFORE header comments
4. [ ] Code structure and formatting preserved
5. [ ] Git diModule name (OS, CAN, SPI, etc.)
          2. .xtend file(s) to convert
          3. Macro definition file(s)

👤 User: 1. OS
         2. D:\Light_AutoSar\...\Os_Task_C.xtend
         3. D:\Light_AutoSar\...\Os_Cfg_H.xtend

🤖 Agent: Module: OS
          Processing Os_Task_C.xtend...
          Found 35 #if directives
          Discovering macros...
          Converting in batches...
          
          Module: OS
          ✅ Os_Task_C.xtend - 35 #if converted, 0 #error blocks preserved, 0 errors
          
          Macro Mappings Used:
          - OS_TASK_COUNT → OsDatabase._Db_TaskList.size
          - OS_RESOURCE_COUNT → OsDatabase._Db_ResCnt
          2. Macro definition file(s)

👤 User: 1. D:\Light_AutoSar\...\Os_Task_C.xtend
         2. D:\Light_AutoSar\...\Os_Cfg_H.xtend

🤖 Agent: Processing Os_Task_C.xtend...
          Found 35 #if directives
          Converting in batches...
          
          ✅ Os_Task_C.xtend - 35 #if converted, 0 #error blocks preserved, 0 errors
          
          Conversion complete!

👤 User: Perfect, thanks!
```

---

## Need More Help?

- **Detailed Instructions:** See [HowToUse.md](./HowToUse.md)
- **Conversion Examples:** See [EXAMPLES.md](./EXAMPLES.md)
- **Overview & Features:** See [README.md](./README.md)
- **Agent Internals:** See [.github/agents/PreprocessorToXtend.agent.md](.github/agents/PreprocessorToXtend.agent.md)

---

**Ready?** Open VS Code, type `@PreprocessorToXtend`, and let the agent do the work! 🚀
