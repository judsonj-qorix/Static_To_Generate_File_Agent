# How to Use: Preprocessor to Xtend Converter

This guide provides step-by-step instructions for using the Preprocessor to Xtend Converter agent.

## Prerequisites

Before you begin, ensure you have:

1. ✅ **VS Code** installed with **GitHub Copilot Chat** extension enabled
2. ✅ **AUTOSAR BSW .xtend files** in your workspace that need conversion (any module)
3. ✅ **Macro definition files** accessible (e.g., `Os_Cfg_H.xtend`, `Can_Cfg_H.xtend`, `Spi_Cfg_H.xtend`)
4. ✅ **Module name** identified (OS, CAN, SPI, LIN, etc.)
5. ✅ **Backup** of your files (recommended)

## Step-by-Step Usage

### Step 1: Open Your Workspace

Open VS Code in the workspace containing your AUTOSAR OS .xtend files.

**Example:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\
```

### Step 2: Invoke the Agent

1. Open **Copilot Chat** (click the chat icon in the sidebar or press `Ctrl+Alt+I`)
2. Type `@PreprocessorToXtend` or select it from the agent picker
3. Press Enter

### Step 3: Provide Required Information

The agent will ask you three questions:

#### Question 1: Module Name

**Prompt:** "Which AUTOSAR BSW module are you working with?"

**Response Examples:**
- `OS` (Operating System)
- `CAN` (CAN  (OS example):**
```
D:\Light_AutoSar\...\osstandardapis\Os_Task_C.xtend
```

**Single file (CAN example):**
```
D:\Light_AutoSar\...\candriver\Can_Irq_C.xtend
```

**Multiple files (one per line):**
```
D:\...\Os_Task_C.xtend
D:\...\Os_Task_H.xtend
D:\...\Os_Event_C.xtend
```

**Wildcard pattern:**
```
D:\Light_AutoSar\...\osstandardapis\*.xtend
```

#### Question 3: Macro Definition File(s) Path

**Prompt:** "Provide the path to .xtend file(s) containing macro definitions"

**Response Examples:**

**OS Module:**
```
D:\Light_AutoSar\...\oscommon\Os_Cfg_H.xtend
```

**CAN Module:**
```
D:\Light_AutoSar\...\cancommon\Can_Cfg_H.xtend
```

**SPI Module:**
```
D:\Light_AutoSar\...\spicommon\Spi_Cfg_H.xtend
```

**Multiple config
**Wildcard pattern:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\osstandardapis\*.xtend
```

#### Question 2: Macro Definition File(s) Path

**Prompt:** "Provide the path to .xtend file(s) containing macro definitions"

**Response:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\oscommon\Os_Cfg_H.xtend
```

**Or multiple files:**
Module: OS
Processing Os_Task_C.xtend...
Found 35 #if directives
- 0 #error blocks to preserve
- 35 conditional blocks to convert

Discovering macro mappings from Os_Cfg_H.xtend...
✅ Found 18 unique macros

Batch 1/4: Converting includes section (4 conversions)
✅ Success - 0 errors

Batch 2/4: Converting Schedule function (5 conversions)
✅ Success - 0 errors

...

Module: OS
✅ Os_Task_C.xtend - 35 #if converted, 0 #error blocks preserved, 0 errors

Macro Mappings Used:
- OS_TASK_COUNT → OsDatabase._Db_TaskList.size
- OS_RESOURCE_COUNT → OsDatabase._Db_ResCnt
- OS_INTERNAL_RESOURCE → OsDatabase._Db_IsIntNonTask
...

**Example Output:**
```
Processing Os_Task_C.xtend...
Found 35 #if directives
- 0 #error blocks to preserve
- 35 conditional blocks to convert

Batch 1/4: Converting includes section (4 conversions)
✅ Success - 0 errors

Batch 2/4: Converting Schedule function (5 conversions)
✅ Success - 0 errors

...

✅ Os_Task_C.xtend - 35 #if converted, 0 #error blocks preserved, 0 errors
```

### Step 5: Verify Results
OS File

**Scenario:** You want to convert just `Os_Alarm_C.xtend`

**Steps:**
1. `@PreprocessorToXtend`
2. Module: `OS`
3. Target file: `D:\...\Os_Alarm_C.xtend`
4. Macro definitions: `D:\...\Os_Cfg_H.xtend`
5
## Common Use Cases

### Use Case 1: Convert Single File

**Scenario:** You want to convert just `Os_Alarm_C.xtend`

**Steps:**
1. `@PreprocessorToXtend`
2. Provide target file path: `D:\...\Os_Alarm_C.xtend`
3. Provide macro definition path: `D:\...\Os_Cfg_H.xtend`
4. Review and confirm
OS Files

**Scenario:** Convert all OS standard API files

**Steps:**
1. `@PreprocessorToXtend`
2. Module: `OS`
3. Target files (wildcard): `D:\...\osstandardapis\Os_*.xtend`
4. Macro definitions: `D:\...\oscommon\Os_Cfg_H.xtend`
5. Agent processes each file sequentially

### Use Case 3: Convert CAN Module Files

**Scenario:** Convert CAN driver interrupt handler
4: Convert Version File (OS Module)

**Scenario:** Converting `Os_Version_C.xtend` which has #error blocks

**Steps:**
1. `@PreprocessorToXtend`
2. Module: `OS`
3. Target: `D:\...\Os_Version_C.xtend`
4. Macro definitions: `D:\...\Os_Cfg_H.xtend`
5
### Use Case 3: Convert with Version File

**Scenario:** Converting `Os_Version_C.xtend` which has #error blocks

**Steps:**
1. `@PreprocessorToXtend`
2. Provide: `D:\...\Os_Version_C.xtend`
3. Provide macro definitions
4. Agent automatically:
   - **Preserves** all `#if...#error...#endif` blocks for version checks
   - **Converts** only the scalability class outer conditional

**Expected Result:**
```c
// PRESERVED - Version validation
#if (OS_KERNEL_AR_RELEASE_MAJOR_VERSION != OS_CFG_AR_RELEASE_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Major Version"
#endif

// CONVERTED - Runtime conditional
«IF (OsDatabase._Db_ScalabilityClass.equals("SC3") || OsDatabase._Db_ScalabilityClass.equals("SC4"))»
  // PRESERVED - Compile-time validation
  #if (OS_APPLICATION_COUNT == OS_PRE_ZERO)
  #error "No application is configured for SC3 and SC4"
  #endif
«ENDIF»
```

## Understanding the Output

### Success Message Format

```
Module: [MODULE_NAME]
✅ [Filename] - X #if converted, Y #error blocks preserved, 0 errors

Macro Mappings Used:
- MACRO_1 → Xtend.expression.1
- MACRO_2 → Xtend.expression.2
```

**Fields:**
- **Module:** The BSW module being processed
- **X #if converted:** Number of conditional blocks successfully converted
- **Y #error blocks preserved:** Number of validation blocks kept unchanged
- **0 errors:** Compilation status (should always be 0)
- **Macro Mappings Used:** List of discovered mappings for documentation

### What Gets Converted

| Original | Converted | Example |
|----------|-----------|---------|
| `#if (condition)` | `«IF condition»` | `#if (OS_TASK_COUNT > 0)` → `«IF (OsDatabase._Db_TaskList.size > 0)»` |
| `#endif` | `«ENDIF»` | `#endif` → `«ENDIF»` |
| `#else` | `«ELSE»` | `#else` → `«ELSE»` |
| `#elif (condition)` | `«ELSEIF condition»` | `#elif (OS_EVENT == STD_ON)` → `«ELSEIF (OsDatabase._Db_Events.size>0)»` |

### What Gets Preserved

**Compile-time error checks remain unchanged:**
```c
#if (OS_KERNEL_SW_MAJOR_VERSION != OS_CFG_SW_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Software Major Version"
#endif
```

## Troubleshooting

### Issue 1: "Macro not found in mapping"

**Symptom:** Agent reports unknown macro

**Solution:**
1. Verify you provided the correct macro definition file path
2. Check if the macro exists in `Os_Cfg_H.xtend` or `Os_PCfg_H.xtend`
3. If it's a custom macro, inform the agent of the correct Xtend expression

**Example Response to Agent:**
```
The macro OS_CUSTOM_FEATURE is defined as:
#define OS_CUSTOM_FEATURE «OsDatabase._Db_CustomFlag»
```

### Issue 2: Compilation errors after conversion

**Symptom:** File doesn't compile after conversion

**Possible Causes:**
1. Incorrect macro mapping
2. Whitespace/formatting issue
3. Missing «ENDIF»

**Solution:**
1. Check the error message in VS Code Problems panel
2. Search for the macro in the definition files
3. Ask the agent to review the specific conversion that failed
4. Restore from backup if needed and retry with corrections

### Issue 3: #if directives still present

**Symptom:** Search finds #if in the file after conversion

**Check:**
1. Are they `#if...#error...#endif` blocks? ✅ These should remain
2. Are they nested within converted blocks? ❌ Report to agent

**Valid remaining #if:**
```c
#if (OS_APPLICATION_COUNT == OS_PRE_ZERO)
#error "No application is configured for SC3 and SC4"
#endif
```

### Issue 4: Function placement incorrect

**Symptom:** «IF» appears after function header comment

**Incorrect:**
```xtend
/*******************************************************************************
** Function Name        : MyFunction
*******************************************************************************/
«IF condition»
FUNC(...) MyFunction(...)
```

**Solution:** Agent should fix this automatically. If not, report the specific function.

## Best Practices

### 1. Start Small

Convert one file first to verify the process works correctly before batch processing.

### 2. Use Version Control

Commit your changes before running the agent:
```bash
git add .
git commit -m "Before preprocessor to Xtend conversion"
```

### 3. Review Changes

Use VS Code's diff view to review conversions:
```bash
git diff Os_Task_C.xtend
```

### 4. Test Compilation

After conversion, ensure your build succeeds:
```bash
# Your build command here
mvn clean compile
```

### 5. Process Related Files Together

Convert header and implementation files in the same session:
```
Os_Task_H.xtend
Os_Task_C.xtend
```

## Example Session Transcript
Which AUTOSAR BSW module? (OS, CAN, SPI, etc.)
2. The .xtend file(s) path that need #if/#endif conversion
3. The path to .xtend file(s) containing macro definitions

User: 1. OS
      2. D:\Light_AutoSar\...\Os_Alarm_C.xtend
      3. D:\Light_AutoSar\...\Os_Cfg_H.xtend

Agent: Module: OS
Processing Os_Alarm_C.xtend...
Found 21 #if directives to convert
- 0 #error blocks to preserve

Discovering macro mappings from Os_Cfg_H.xtend...
✅ Found 12 unique macros

Converting includes section...
✅ 4 conversions successful

Converting Os_CheckAlarmActivation function...
✅ 3 conversions successful

...

Module: OS
✅ Os_Alarm_C.xtend - 21 #if converted, 0 #error blocks preserved, 0 errors

Macro Mappings Used:
- OS_ALARM_COUNT → OsDatabase._Db_AlarmList.size
- OS_COUNTER_COUNT → OsDatabase._Db_CounterList.size
- OS_TIMING_PROTECTION → (OsDatabase._Db_gtimeprot.size>0)

Converting Os_CheckAlarmActivation function...
✅ 3 conversions successful

...

✅ Os_Alarm_C.xtend - 21 #if converted, 0 #error blocks preserved, 0 errors

All conversions complete! The file compiles successfully.
```

## Advanced Usage

### Custom Macro Definitions

If you have project-specific macros not in the standard mapping:

1. Invoke the agent normally
2. When it encounters an unknown macro, provide the mapping:
   ```
   CUSTOM_MACRO_NAME should map to: OsDatabase._Db_CustomValue
   ```
3. Agent will use this mapping for the session

### Selective Conversion

To convert only specific sections:

1. Comment out #if blocks you want to skip temporarily:
   ```c
   //#if (SKIP_THIS)
   // code
   //#endif
   ```
2. Run the agent
3. Manually uncomment the skipped sections

### Dry Run Review

Ask the agent to show you what it will convert before making changes:

```
@PreprocessorToXtend show me what you would convert in Os_Task_C.xtend without making changes
```

## FAQ

**Q: Will this modify my original files?**  
A: Yes, the agent edits files in place. Always backup or commit before running.

**Q: Can I undo the conversions?**  
A: Yes, use `Ctrl+Z` immediately after, or revert via Git if you committed beforehand.

**Q: How long does conversion take?**  
A: Depends on file size. Typically 10-30 seconds per file with 20-30 conversions.

**Q: Can I convert multiple files at once?**  
A: Yes, provide multiple paths or use wildcards.

**Q: What if I have nested #if blocks?**  
A: The agent handles nested conditionals correctly, preserving nesting structure.

**Q: Are comments preserved?**  
A: Yes, all comments, formatting, and code structure are preserved.

## Getting Help

If you encounter issues:

1. Check this guide's Troubleshooting section
2. Review the agent's macro mapping table in `PreprocessorToXtend.agent.md`
3. Verify your macro definition files are correct
4. Restore from backup and retry with additional context

---

**Ready to convert?** Open VS Code and type `@PreprocessorToXtend` to get started!
