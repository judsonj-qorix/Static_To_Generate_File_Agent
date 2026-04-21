# Quick Start Guide - Xtend Template Generator Agent

**Copyright (c) 2026 Qorix**

## 🚀 Quick Start (3 Steps)

### Step 1: Open This Repository in VS Code
Open the `Static_To_Generate_File_Agent` folder in VS Code. The agent will be automatically discovered.

### Step 2: Invoke the Agent
In GitHub Copilot Chat, type:
```
@xtend-generator Generate templates for Os_YourModule
```

### Step 3: Provide 3 Required Inputs

The agent will ask for exactly **3 paths**. Prepare these in advance:

#### ✅ Input 1: Static Source Directory (.c files)
```
Example: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\src\
```

#### ✅ Input 2: Static Header Directory (.h files)  
```
Example: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\inc\
```

#### ✅ Input 3: Target Locations (2 paths)
**A) Xtend output directory:**
```
Example: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\osstandardapis\
```

**B) Generator file:**
```
Example: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\ostc375tp\Generateostc375tp.xtend
```

---

## 📋 Checklist Before You Start

Prepare these answers:

- [ ] Where are my **.c files**? (full path)
- [ ] Where are my **.h files**? (full path)
- [ ] Where should **.xtend files** be created? (full path)
- [ ] Where is my **generator file** (Generateostc375tp.xtend or similar)? (full path)

---

## 💬 Example Conversation

```
You: @xtend-generator Generate templates for Os_Isr

Agent: I need 3 inputs to generate Xtend templates:
       1. Static source directory (.c files): ?
       2. Static header directory (.h files): ?
       3. Target output directory and generator file: ?
       Please provide all 3 paths to proceed.

You: 1. D:\AutoSar\oscommon\ssc\src\
     2. D:\AutoSar\oscommon\ssc\inc\
     3. Output: D:\AutoSar\ostc375tp\codegen\osstandardapis\
        Generator: D:\AutoSar\ostc375tp\codegen\ostc375tp\Generateostc375tp.xtend

Agent: [Analyzes files, generates templates, updates generator, verifies]
       
       ✅ Module Analysis Complete
       ✅ Template Generation Complete:
          - Created: Os_Isr_H.xtend
          - Created: Os_Isr_C.xtend
       ✅ Integration Complete
       ✅ Verification: PASSED
```

---

## 📦 What Gets Generated?

For module `Os_YourModule`, the agent creates:

1. **Os_YourModule_H.xtend** - Header template (extends Cfg_H_Template<Os>)
2. **Os_YourModule_C.xtend** - Source template (extends Cfg_C_Template<Os>)
3. **Updates Generateostc375tp.xtend** - Adds imports and invocation blocks

---

## 🔄 Generate Multiple Modules

Process several modules in one session:

```
@xtend-generator Generate templates for Os_Isr, Os_Protection, Os_Multicore
```

The agent processes each sequentially and updates the generator once at the end.

---

## ✅ Quality Guarantees

The agent ensures:
- ✅ **Complete content capture** (no abbreviations or placeholders)
- ✅ **Correct syntax** (proper backslashes, quotes, brackets)
- ✅ **Pattern consistency** (follows existing template patterns)
- ✅ **Compilation verification** (checks for errors before finishing)
- ✅ **Proper integration** (imports and invocations added correctly)

---

## 🎯 Supported Module Types

Works with any AUTOSAR OS module:

**Standard APIs:**
- Task, Alarm, Counter, Event, Error, Kernel, Stack, Version, Isr

**Common/Platform:**
- Resource, IOC, Application, Peripheral, SpinLock, TimerProtection, SchedTable

**Core Headers:**
- Os.h, Os_Definition.h, Os_Types.h

---

## 📁 File Structure

```
Static_To_Generate_File_Agent/
├── .github/
│   └── agents/
│       └── xtend-generator.agent.md    ← The AI agent  
├── README.md                           ← Detailed documentation
└── QUICK_START.md                      ← This file
```

---

## 🆘 Troubleshooting

**Agent doesn't appear in chat?**
- Ensure this folder is opened as a workspace in VS Code
- Type `@` in chat and check if "xtend-generator" appears in the list
- Restart VS Code if needed

**Agent won't start?**
- Make sure you provide ALL 3 input paths
- Verify paths exist and are accessible
- Use absolute paths (not relative)

**Templates have errors?**
- Agent automatically verifies and fixes common issues
- Check the generated .xtend files for compilation errors
- Report any persistent issues

---

## 📞 Need Help?

See [README.md](README.md) for comprehensive documentation including:
- Complete workflow explanation
- Technical details and patterns
- Error handling procedures
- Batch processing instructions

---

## 🎓 Tips for Best Results

1. **Have paths ready** - Prepare all 3 input paths before invoking the agent
2. **Check file existence** - Ensure source files exist in specified directories
3. **One module first** - Test with a single module before batch processing
4. **Review output** - Verify generated templates match your requirements
5. **Keep patterns** - Generated files follow existing patterns automatically

---

**Ready to generate? Type in Copilot Chat:**
```
@xtend-generator Generate templates for Os_YourModuleName
```

---

**Version**: 1.0  
**Last Updated**: April 2026
