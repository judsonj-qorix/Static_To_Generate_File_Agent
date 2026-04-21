# How to Use the Xtend Template Generator Agent in VS Code Chat

**Copyright (c) 2026 Qorix**

This guide shows you exactly how to invoke and use the Xtend Template Generator agent in VS Code's GitHub Copilot Chat.

---

## 🎯 Step-by-Step Instructions

### Step 1: Open the Agent Repository in VS Code

You must open this folder as your workspace for VS Code to discover the agent.

**Option A: Using VS Code Menu**
1. Open VS Code
2. Go to **File → Open Folder**
3. Navigate to: `D:\Light_AutoSar\Static_To_Generate_File_Agent`
4. Click **Select Folder**

**Option B: Using Command Line**
```powershell
cd D:\Light_AutoSar\Static_To_Generate_File_Agent
code .
```

**Option C: Using Windows Explorer**
1. Navigate to `D:\Light_AutoSar\Static_To_Generate_File_Agent` in File Explorer
2. Right-click inside the folder
3. Select **Open with Code**

---

### Step 2: Open GitHub Copilot Chat

Once VS Code is open with the agent repository:

**Option A: Using Sidebar Icon**
- Click the **Chat icon** in the Activity Bar (left sidebar)

**Option B: Using Keyboard Shortcut**
- Press `Ctrl+Alt+I` (Windows/Linux)
- Press `Cmd+Alt+I` (Mac)

**Option C: Using Command Palette**
- Press `Ctrl+Shift+P` (or `F1`)
- Type: "Chat: Focus on Chat View"
- Press Enter

**Option D: Using Menu**
- Go to **View → Open View → Chat**

---

### Step 3: Invoke Your Custom Agent

In the chat input box at the bottom, type `@` to see available agents:

```
Available Agents:
  @workspace        ← Default workspace agent
  @vscode           ← VS Code features agent
  @terminal         ← Terminal agent
  @xtend-generator  ← YOUR CUSTOM AGENT ✨
```

**Select the agent by typing:**
```
@xtend-generator
```

Then add your request:
```
@xtend-generator Generate templates for Os_Isr
```

Or for multiple modules:
```
@xtend-generator Generate templates for Os_Isr, Os_Protection, Os_Multicore
```

---

### Step 4: Provide the 3 Required Inputs

The agent will respond with a request for inputs:

```
I need 3 inputs to generate Xtend templates:

1. Static source directory (.c files): ?
2. Static header directory (.h files): ?
3. Target output directory and generator file: ?

Please provide all 3 paths to proceed.
```

**You respond with your paths:**

```
1. D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\src\

2. D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\inc\

3. Output: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\osstandardapis\
   Generator: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\ostc375tp\Generateostc375tp.xtend
```

**💡 Tip:** Use the [INPUT_CONFIG_TEMPLATE.md](INPUT_CONFIG_TEMPLATE.md) file to prepare your paths in advance!

---

### Step 5: Watch the Agent Work

The agent will automatically execute these steps:

1. **✅ Validate Inputs** - Verify all paths exist and are accessible
2. **✅ Analyze Source Files** - Read and understand .c and .h files
3. **✅ Generate Templates** - Create Os_ModuleName_H.xtend and Os_ModuleName_C.xtend
4. **✅ Update Generator** - Add imports and invocations to Generateostc375tp.xtend
5. **✅ Verify Compilation** - Check for errors
6. **✅ Report Results** - Confirm success with file locations

**Example Output:**
```
✅ Input validation passed

✅ Module Analysis Complete:
   - Source: Os_Isr.c (892 lines)
   - Header: Os_Isr.h (234 lines)
   - Functions identified: 15
   - Inline functions: 4

✅ Template Generation Complete:
   - Created: Os_Isr_H.xtend
   - Created: Os_Isr_C.xtend
   - No compilation errors

✅ Integration Complete:
   - Updated: Generateostc375tp.xtend
   - Added imports and invocations
   - Verification: PASSED

All templates generated successfully!
```

---

## 🔍 Troubleshooting

### Issue: Agent Doesn't Appear in @ Menu

**Symptoms:** When you type `@` in chat, `@xtend-generator` is not listed

**Solutions:**

1. **Verify workspace folder is correct**
   - Check bottom left of VS Code: should show "STATIC_TO_GENERATE_FILE_AGENT"
   - If not, close and re-open the correct folder

2. **Check agent file exists**
   - Navigate to `.github\agents\xtend-generator.agent.md`
   - File should be present and not empty

3. **Restart VS Code**
   - Close all VS Code windows
   - Reopen the agent repository folder
   - Wait a few seconds for Copilot to load

4. **Try typing the full name**
   - Even if not visible in menu, try typing: `@xtend-generator`
   - The agent may work even if not shown in autocomplete

5. **Reload window**
   - Press `Ctrl+Shift+P`
   - Type: "Developer: Reload Window"
   - Press Enter

---

### Issue: Agent Appears But Won't Respond

**Symptoms:** Agent is listed but doesn't reply when invoked

**Solutions:**

1. **Check GitHub Copilot status**
   - Look at bottom right status bar
   - Should show Copilot icon (not crossed out)
   - Click icon to verify you're signed in

2. **Verify Copilot subscription is active**
   - Go to: https://github.com/settings/copilot
   - Check your subscription status

3. **Check network connection**
   - Copilot requires internet connectivity
   - Verify you can access github.com

4. **Clear chat history**
   - Start a new chat conversation
   - Click the "+" icon in chat panel

5. **Check VS Code version**
   - Minimum: VS Code 1.85 or later
   - Update if needed: **Help → Check for Updates**

---

### Issue: Agent Starts But Errors During Generation

**Symptoms:** Agent begins work but encounters errors

**Solutions:**

1. **Verify all 3 input paths are correct**
   - Paths must be absolute (full paths)
   - Paths must exist and be accessible
   - Check for typos

2. **Verify source files exist**
   - Check that .c and .h files exist in specified directories
   - Example: If generating Os_Isr, ensure Os_Isr.c and Os_Isr.h exist

3. **Check write permissions**
   - You must have write access to output directory
   - Try creating a test file manually in that location

4. **Verify generator file path**
   - Generateostc375tp.xtend must exist at specified path
   - File must be writable (not read-only)

5. **Check file paths in error message**
   - Agent will report specific file it cannot access
   - Fix that specific path issue

---

### Issue: Agent Completes But Files Have Errors

**Symptoms:** Templates are generated but have compilation issues

**Solutions:**

1. **Check generated files**
   - Open the .xtend files created
   - Look for syntax errors highlighted by VS Code

2. **Review error messages**
   - Agent should have caught most errors
   - If not, report specific error for troubleshooting

3. **Verify source file content**
   - Ensure source .c/.h files are not corrupted
   - Check for unusual syntax in source files

4. **Re-run generation**
   - Sometimes a fresh run resolves issues
   - Agent has self-correction capabilities

---

## 💡 Usage Tips

### Tip 1: Prepare Paths in Advance

Use the [INPUT_CONFIG_TEMPLATE.md](INPUT_CONFIG_TEMPLATE.md) file:
1. Copy the template
2. Fill in your 3 paths
3. Keep it open in a text editor
4. Copy-paste when agent asks

**Saves time and reduces errors!**

---

### Tip 2: Test With One Module First

Before batch processing:
1. Pick a simple module (e.g., Os_Version)
2. Generate templates for just that one
3. Verify output looks correct
4. Then proceed with multiple modules

**Builds confidence in the process!**

---

### Tip 3: Verify Paths Exist Before Starting

Quick checklist:
- [ ] Open Input 1 path in File Explorer - does it contain .c files?
- [ ] Open Input 2 path in File Explorer - does it contain .h files?
- [ ] Open Input 3 Output path - does the directory exist?
- [ ] Open Input 3 Generator file - does Generateostc375tp.xtend exist there?

**Prevents "file not found" errors!**

---

### Tip 4: Use Absolute Paths, Not Relative

❌ **Don't use:**
```
..\..\oscommon\ssc\src\
src\
..\inc\
```

✅ **Do use:**
```
D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\src\
```

**Absolute paths always work!**

---

### Tip 5: Batch Processing for Multiple Modules

When generating several modules:

```
@xtend-generator Generate templates for Os_Isr, Os_Protection, Os_Multicore
```

The agent will:
- Process each module sequentially
- Use the same 3 input paths for all
- Update generator file once at the end
- Report status for each module

**More efficient than one-by-one!**

---

### Tip 6: Review Generated Files

After agent completes:
1. Open the generated .xtend files
2. Verify content looks complete (no placeholders)
3. Check Generateostc375tp.xtend for new imports/invocations
4. Run a test build if possible

**Verification ensures quality!**

---

## 📋 Quick Reference Card

**Agent Name:** `@xtend-generator`

**Location:** `D:\Light_AutoSar\Static_To_Generate_File_Agent\.github\agents\xtend-generator.agent.md`

**Invocation:**
```
@xtend-generator Generate templates for Os_ModuleName
```

**Required Inputs (ALL 3 MANDATORY):**

| # | Input | Example |
|---|-------|---------|
| 1 | Static source directory | `D:\...\oscommon\ssc\src\` |
| 2 | Static header directory | `D:\...\oscommon\ssc\inc\` |
| 3A | Xtend output directory | `D:\...\codegen\osstandardapis\` |
| 3B | Generator file path | `D:\...\Generateostc375tp.xtend` |

**What Gets Generated:**
- `Os_ModuleName_H.xtend`
- `Os_ModuleName_C.xtend`
- Updates to `Generateostc375tp.xtend`

**Success Criteria:**
- ✅ No compilation errors
- ✅ Complete content capture
- ✅ Proper integration
- ✅ Pattern consistency

---

## 🎓 Example Session Walkthrough

**Complete example from start to finish:**

### 1. Open Repository
```powershell
cd D:\Light_AutoSar\Static_To_Generate_File_Agent
code .
```

### 2. Open Chat
Press `Ctrl+Alt+I`

### 3. Invoke Agent
Type in chat:
```
@xtend-generator Generate templates for Os_Peripheral
```

### 4. Agent Responds
```
I need 3 inputs to generate Xtend templates:

1. Static source directory (.c files): ?
2. Static header directory (.h files): ?
3. Target output directory and generator file: ?

Please provide all 3 paths to proceed.
```

### 5. You Provide Paths
```
1. D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\src\

2. D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.oscommon\ssc\inc\

3. Output: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\oscommon\
   Generator: D:\Light_AutoSar\Code_Implementation\Os_Code_23-11_TC375_2\com.qorix.qdc.bsw.ostc375tp\src\com\qorix\qdc\bsw\ostc375tp\codegen\ostc375tp\Generateostc375tp.xtend
```

### 6. Agent Works
```
✅ Input validation passed
✅ Module Analysis Complete: Os_Peripheral.c (456 lines), Os_Peripheral.h (123 lines)
✅ Template Generation Complete: Os_Peripheral_H.xtend, Os_Peripheral_C.xtend
✅ Integration Complete: Updated Generateostc375tp.xtend
✅ Verification: PASSED

All templates generated successfully!
```

### 7. Review Output
Navigate to output directory and verify:
- `Os_Peripheral_H.xtend` exists
- `Os_Peripheral_C.xtend` exists
- Both files have no syntax errors
- `Generateostc375tp.xtend` has new imports and invocations

**Done! 🎉**

---

## 📞 Need More Help?

- **Quick Start:** See [QUICK_START.md](QUICK_START.md)
- **Input Template:** See [INPUT_CONFIG_TEMPLATE.md](INPUT_CONFIG_TEMPLATE.md)
- **Full Documentation:** See [README.md](README.md)
- **Agent Details:** See [.github/agents/xtend-generator.agent.md](.github/agents/xtend-generator.agent.md)

---

## 🚀 Ready to Start?

1. ✅ Open `D:\Light_AutoSar\Static_To_Generate_File_Agent` in VS Code
2. ✅ Open Chat (`Ctrl+Alt+I`)
3. ✅ Type: `@xtend-generator Generate templates for Os_YourModule`
4. ✅ Provide your 3 input paths
5. ✅ Let the agent do the work!

---

**Version:** 1.0  
**Last Updated:** April 2026  
**Copyright:** (c) Qorix - Internal Use Only
