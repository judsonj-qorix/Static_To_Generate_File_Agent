# Preprocessor to Xtend Converter

## Overview

This agent automates the conversion of C preprocessor conditional compilation directives (`#if`/`#endif`) to Xtend template conditionals (`«IF»`/`«ENDIF»`) in AUTOSAR BSW code generation files **for any module** (OS, CAN, LIN, SPI, FLS, MCU, PORT, DIO, etc.).

## Purpose

**Problem:** AUTOSAR BSW code uses C preprocessor macros for conditional compilation, which prevents runtime flexibility and complicates code generation.

**Solution:** Convert compile-time preprocessor conditionals to Xtend template conditionals, enabling runtime code generation based on configuration for any AUTOSAR BSW module.

## Key Features

- ✅ **Module-agnostic** - Works with any AUTOSAR BSW module (OS, CAN, LIN, SPI, etc.)
- ✅ Automated conversion of `#if`/`#endif` to `«IF»`/`«ENDIF»`
- ✅ **Dynamic macro discovery** - Learns mappings from your config files
- ✅ Preserves compile-time validation (#error blocks) unchanged
- ✅ Correct placement of conditionals relative to function comments
- ✅ Batch processing with error verification
- ✅ Reports discovered macro mappings for documentation

## What Gets Converted

### Converted: Conditional Code Blocks

```c
// BEFORE
#if (OS_TASK_COUNT > OS_PRE_ZERO)
FUNC(StatusType, OS_CODE) ActivateTask(TaskType TaskID)
{
  // function implementation
}
#endif

// AFTER
«IF (OsDatabase._Db_TaskList.size > 0)»
FUNC(StatusType, OS_CODE) ActivateTask(TaskType TaskID)
{
  // function implementation
}
«ENDIF»
```

### Preserved: Version Validation Blocks

```c
// UNCHANGED - These remain as preprocessor directives
#if (OS_KERNEL_AR_RELEASE_MAJOR_VERSION != OS_CFG_AR_RELEASE_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Major Version"
#endif
```

## File Structure

```
PreCompileCheck_To_Xtend_Check/
├── .github/
│   └── agents/
│       └── PreprocessorToXtend.agent.md    # The conversion agent
├── README.md                               # This file
└── HowToUse.md                            # Step-by-step usage guide
```

## Requirements

- VS Code BSW .xtend source files (any module)
- Xtend macro definition files (e.g., Os_Cfg_H.xtend, Can_Cfg_H.xtend, Spi_
- Xtend macro definition files (Os_Cfg_H.xtend, Os_PCfg_H.xtend)

## Quick Start

1. Open VS Code in a workspace containing your AUTOSAR BSW .xtend files
2. Open Copilot Chat
3. Type `@PreprocessorToXtend` to invoke the agent
4. Provide the requested information when prompted:
   - Module name (OS, CAN, SPI, etc.)
   - Target file paths
   - Macro definition file paths
5. Review and confirm the conversions
How Macro Mapping Works

The agent **dynamically discovers** macro mappings from your configuration files rather than using hardcoded tables.

### Example Discovery Process

**Your macro definition file (Os_Cfg_H.xtend):**
```xtend
#define OS_TASK_COUNT «OsDatabase._Db_TaskList.size»
#define OS_ERROR_HOOK «stdOn(module.osOS.osHooks.osErrorHook)»
```

**Agent discovers:**
- `OS_TASK_COUNT` → `OsDatabase._Db_TaskList.size`
- `OS_ERROR_HOOK == STD_ON` → `module.osOS.osHooks.osErrorHook`

**Applies conversion:**
```c
#if (OS_TASK_COUNT > OS_PRE_ZERO)  →  «IF (OsDatabase._Db_TaskList.size > 0)»
#if (OS_ERROR_HOOK == STD_ON)      →  «IF module.osOS.osHooks.osErrorHook»
```
Modules & Files

Works with **any AUTOSAR BSW module**. Examples:

### OS Module
- `Os_Alarm_C.xtend`, `Os_Task_C.xtend`, `Os_Event_C.xtend`, etc.
- Config: `Os_Cfg_H.xtend`, `Os_PCfg_H.xtend`

### CAN Module
- `Can_Irq_C.xtend`, `Can_Hw_C.xtend`, `Can_General_C.xtend`, etc.
- Config: `Can_Cfg_H.xtend`, `Can_Hardware_H.xtend`

### SPI Module
- `Spi_Driver_C.xtend`, `Spi_Irq_C.xtend`, etc.
- Config: `Spi_Cfg_H.xtend`, `Spi_Hardware_H.xtend`

### LIN Module
- `Lin_Irq_C.xtend`, `Lin_Driver_C.xtend`, etc.
- Config: `Lin_Cfg_H.xtend`

### Other Modules
- FLS, MCU, PORT, DIO, GPT, ICU, PWM, ADC, WDG, etc.
- **Any .xtend file with #if directives can be converted**
## Supported Files

Typically used for AUTOSAR OS modules:
- `Os_Alarm_C.xtend`, `Os_Alarm_H.xtend`
- `Os_Counter_C.xtend`, `Os_Counter_H.xtend`
- `Os_Error_C.xtend`, `Os_Error_H.xtend`
- `Os_Event_C.xtend`, `Os_Event_H.xtend`
- `Os_Kernel_C.xtend`, `Os_Kernel_H.xtend`
- `Os_Task_C.xtend`, `Os_Task_H.xtend`
- `Os_Stack_C.xtend`
- `Os_Version_C.xtend`
- `Os_Definition_H.xtend`
- `Os_H.xtend`
- And more...

## License

Copyright © Qorix. All rights reserved.

## Support

For issues or questions:
1. Check [HowToUse.md](./HowToUse.md) for detailed guidance
2. Review the agent's macro mapping table
3. Verify your macro definition files are accessible
4. Ensure file paths are absolute and correct

## Version History

- **v1.0** - Initial release with automatic conversion and #error preservation
