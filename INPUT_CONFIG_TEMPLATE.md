# Input Configuration Template

**Use this template to prepare your 3 required inputs before invoking the agent.**

Copy this file, fill in your paths, and have it ready when the agent asks for inputs.

---

## Configuration for Module: _________________

### Input 1: Static Source Directory
**Description:** Directory containing .c source files  
**Path:**
```
FILL_IN_PATH_HERE
```

**Example:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\src\
```

**What's here:** Os_Task.c, Os_Alarm.c, Os_Error.c, etc.

---

### Input 2: Static Header Directory
**Description:** Directory containing .h header files  
**Path:**
```
FILL_IN_PATH_HERE
```

**Example:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\inc\
```

**What's here:** Os_Task.h, Os_Alarm.h, Os_Error.h, etc.

---

### Input 3A: Xtend Output Directory
**Description:** Where generated .xtend template files will be created  
**Path:**
```
FILL_IN_PATH_HERE
```

**Example (Standard APIs):**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\osstandardapis\
```

**Example (Common/Platform modules):**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\oscommon\
```

**What will be created here:** Os_YourModule_H.xtend, Os_YourModule_C.xtend

---

### Input 3B: Generator File Path
**Description:** Path to main generator file that orchestrates all templates  
**Path:**
```
FILL_IN_PATH_HERE
```

**Example:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\ostc375tp\Generateostc375tp.xtend
```

**What happens:** Agent adds import statements and invocation blocks to this file

---

## Quick Copy-Paste Format

When the agent asks for inputs, provide in this format:

```
1. D:\path\to\src\

2. D:\path\to\inc\

3. Output: D:\path\to\xtend\output\
   Generator: D:\path\to\Generateostc375tp.xtend
```

---

## Path Requirements

✅ **Use absolute paths** (full paths starting from drive letter)  
✅ **Include trailing backslash** for directories  
✅ **Verify paths exist** before providing to agent  
✅ **Check file permissions** (read/write access required)  

❌ **Don't use relative paths** (e.g., `..\..\src\`)  
❌ **Don't use environment variables** (e.g., `%PROJECT%\src\`)  
❌ **Don't use forward slashes** on Windows (use `\` not `/`)  

---

## Validation Checklist

Before invoking the agent, verify:

- [ ] **Input 1 path exists** and contains .c files
- [ ] **Input 2 path exists** and contains .h files  
- [ ] **Input 3A path exists** (output directory)
- [ ] **Input 3B file exists** (Generateostc375tp.xtend)
- [ ] All paths are **absolute** (start with drive letter)
- [ ] You have **write permissions** to output directory
- [ ] Source files for your module exist (e.g., Os_YourModule.c and .h)

---

## Multiple Module Configuration

If generating multiple modules in one session, ensure all share the same 3 input paths:

**Modules to generate:**
- [ ] Os_Module1
- [ ] Os_Module2  
- [ ] Os_Module3

**Single configuration applies to all:**
- Same source directory (Input 1)
- Same header directory (Input 2)
- Same output directory (Input 3A)
- Same generator file (Input 3B)

---

## Example: Real Configuration

```
Module: Os_Isr

Input 1: D:\AutoSar\Project_X\common\ssc\src\

Input 2: D:\AutoSar\Project_X\common\ssc\inc\

Input 3: 
  Output: D:\AutoSar\Project_X\tc375tp\codegen\osstandardapis\
  Generator: D:\AutoSar\Project_X\tc375tp\codegen\ostc375tp\Generateostc375tp.xtend

Files to process:
- Os_Isr.c (from Input 1)
- Os_Isr.h (from Input 2)

Files to generate:
- Os_Isr_H.xtend (to Input 3 Output)
- Os_Isr_C.xtend (to Input 3 Output)

File to update:
- Generateostc375tp.xtend (Input 3 Generator)
```

---

## Troubleshooting Path Issues

**Problem:** "Directory not found"  
**Solution:** Verify path exists, check for typos, use absolute path

**Problem:** "File not found"  
**Solution:** Ensure .c/.h files exist in specified directories

**Problem:** "Permission denied"  
**Solution:** Check write permissions on output directory

**Problem:** "Generator file not found"  
**Solution:** Verify Generateostc375tp.xtend path is correct and file exists

---

## Need Help?

- See [QUICK_START.md](QUICK_START.md) for step-by-step usage
- See [README.md](README.md) for comprehensive documentation
- Check agent file: `.github\agents\xtend-generator.agent.md`

---

**Ready? Fill in your paths above and invoke the agent:**
```
@xtend-generator Generate templates for Os_YourModule
```
