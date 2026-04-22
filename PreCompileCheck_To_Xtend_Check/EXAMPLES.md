# Conversion Examples

This document provides detailed examples of how the Preprocessor to Xtend Converter handles different scenarios.

## Example 1: Simple Function Guard

### Before
```c
#if (OS_TASK_COUNT > OS_PRE_ZERO)
#define OS_START_SEC_CODE
#include "Os_MemMap.h"
FUNC(StatusType, OS_CODE) ActivateTask(TaskType TaskID)
{
  // function body
}
#define OS_STOP_SEC_CODE
#include "Os_MemMap.h"
#endif
```

### After
```xtend
«IF (OsDatabase._Db_TaskList.size > 0)»
#define OS_START_SEC_CODE
#include "Os_MemMap.h"
FUNC(StatusType, OS_CODE) ActivateTask(TaskType TaskID)
{
  // function body
}
#define OS_STOP_SEC_CODE
#include "Os_MemMap.h"
«ENDIF»
```

---

## Example 2: Include Guards

### Before
```c
#if (OS_RESOURCE_COUNT > OS_PRE_ZERO)
#include "Os_Resource.h"
#endif
#if (OS_SPINLOCK_COUNT > OS_PRE_ZERO)
#include "Os_SpinLock.h"
#endif
```

### After
```xtend
«IF (OsDatabase._Db_ResCnt > 0)»
#include "Os_Resource.h"
«ENDIF»
«IF (OsDatabase._Db_SpinLockList.size > 0)»
#include "Os_SpinLock.h"
«ENDIF»
```

---

## Example 3: Nested Conditionals

### Before
```c
#if (OS_TASK_COUNT > OS_PRE_ZERO)
FUNC(StatusType, OS_CODE) Schedule(void)
{
  #if (OS_INTERNAL_RESOURCE == STD_ON)
  const Os_StaticTask *LpStaticTask;
  #endif
  
  #if (OS_INTERNAL_RESOURCE == STD_ON)
  LpStaticTask = LpCoreState->pStaticTask;
  #endif
}
#endif
```

### After
```xtend
«IF (OsDatabase._Db_TaskList.size > 0)»
FUNC(StatusType, OS_CODE) Schedule(void)
{
  «IF OsDatabase._Db_IsIntNonTask»
  const Os_StaticTask *LpStaticTask;
  «ENDIF»
  
  «IF OsDatabase._Db_IsIntNonTask»
  LpStaticTask = LpCoreState->pStaticTask;
  «ENDIF»
}
«ENDIF»
```

---

## Example 4: If-Else Pattern

### Before
```c
#if (OS_RESOURCE_COUNT > OS_PRE_ZERO)
if ((Os_Resource*)NULL_PTR == LpStaticTask->pTask->pResources)
{
  LpLinkTask->ucPriority = LpStaticTask->ucBasePriority;
}
else
{
  LpLinkTask->ucPriority = LpStaticTask->pTask->pResources->ucOwnerPrevPrio;
}
#else
LpLinkTask->ucPriority = LpStaticTask->ucBasePriority;
#endif
```

### After
```xtend
«IF (OsDatabase._Db_ResCnt > 0)»
if ((Os_Resource*)NULL_PTR == LpStaticTask->pTask->pResources)
{
  LpLinkTask->ucPriority = LpStaticTask->ucBasePriority;
}
else
{
  LpLinkTask->ucPriority = LpStaticTask->pTask->pResources->ucOwnerPrevPrio;
}
«ELSE»
LpLinkTask->ucPriority = LpStaticTask->ucBasePriority;
«ENDIF»
```

---

## Example 5: Function with Header Comment (Correct Placement)

### Before
```c
/*******************************************************************************
** Function Name        : TerminateTask
** Service ID           : OSServiceId_TerminateTask
** Description          : This service causes termination of calling task
** Sync/Async           : Synchronous
** Re-entrancy          : Re-entrant
*******************************************************************************/
#if (OS_TASK_COUNT > OS_PRE_ZERO)
#define OS_START_SEC_CODE
#include "Os_MemMap.h"
FUNC(StatusType, OS_CODE) TerminateTask(void)
{
  // implementation
}
#define OS_STOP_SEC_CODE
#include "Os_MemMap.h"
#endif
```

### After  
```xtend
«IF (OsDatabase._Db_TaskList.size > 0)»
/*******************************************************************************
** Function Name        : TerminateTask
** Service ID           : OSServiceId_TerminateTask
** Description          : This service causes termination of calling task
** Sync/Async           : Synchronous
** Re-entrancy          : Re-entrant
*******************************************************************************/
#define OS_START_SEC_CODE
#include "Os_MemMap.h"
FUNC(StatusType, OS_CODE) TerminateTask(void)
{
  // implementation
}
#define OS_STOP_SEC_CODE
#include "Os_MemMap.h"
«ENDIF»
```

**Note:** The «IF» moves **BEFORE** the header comment block!

---

## Example 6: Version Validation - PRESERVED (No Conversion)

### Before
```c
#if (OS_KERNEL_AR_RELEASE_MAJOR_VERSION != OS_CFG_AR_RELEASE_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Major Version"
#endif

#if (OS_KERNEL_AR_RELEASE_MINOR_VERSION != OS_CFG_AR_RELEASE_MINOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Minor Version"
#endif
```

### After
```c
#if (OS_KERNEL_AR_RELEASE_MAJOR_VERSION != OS_CFG_AR_RELEASE_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Major Version"
#endif

#if (OS_KERNEL_AR_RELEASE_MINOR_VERSION != OS_CFG_AR_RELEASE_MINOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Minor Version"
#endif
```

**No changes!** All `#if...#error...#endif` blocks are preserved.

---

## Example 7: Mixed Conversion and Preservation

### Before
```c
/*******************************************************************************
**                      Version Check
*******************************************************************************/
// THESE REMAIN UNCHANGED (compile-time validation)
#if (OS_KERNEL_AR_RELEASE_MAJOR_VERSION != OS_CFG_AR_RELEASE_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Major Version"
#endif

#if (OS_KERNEL_SW_MAJOR_VERSION != OS_CFG_SW_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Software Major Version"
#endif

// THIS GETS CONVERTED (runtime conditional)
#if ((OS_SCALABILITY_CLASS == OS_SC3) || (OS_SCALABILITY_CLASS == OS_SC4))
  // THESE REMAIN UNCHANGED (nested compile-time validation)
  #if (OS_APPLICATION_COUNT == OS_PRE_ZERO)
  #error "No application is configured for SC3 and SC4"
  #endif
  
  #if (OS_STATUS != OS_EXTENDED)
  #error "Os Status should be extended for Os Scalability Class SC3 or SC4"
  #endif
#endif
```

### After
```c
/*******************************************************************************
**                      Version Check
*******************************************************************************/
// PRESERVED - Version validation
#if (OS_KERNEL_AR_RELEASE_MAJOR_VERSION != OS_CFG_AR_RELEASE_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Specification Major Version"
#endif

#if (OS_KERNEL_SW_MAJOR_VERSION != OS_CFG_SW_MAJOR_VERSION)
#error "Os_Version.c : Mismatch in Software Major Version"
#endif

// CONVERTED - Outer conditional becomes Xtend
«IF (OsDatabase._Db_ScalabilityClass.equals("SC3") || OsDatabase._Db_ScalabilityClass.equals("SC4"))»
  // PRESERVED - Inner validation blocks
  #if (OS_APPLICATION_COUNT == OS_PRE_ZERO)
  #error "No application is configured for SC3 and SC4"
  #endif
  
  #if (OS_STATUS != OS_EXTENDED)
  #error "Os Status should be extended for Os Scalability Class SC3 or SC4"
  #endif
«ENDIF»
```

**Key insight:** 
- Outer `#if` checking scalability class → **CONVERTED** (runtime conditional)
- Inner `#if...#error...#endif` blocks → **PRESERVED** (compile-time validation)

---

## Example 8: Complex Compound Condition

### Before
```c
#if (((OS_STATUS == OS_EXTENDED) || (OS_INTERNAL_RESOURCE == STD_ON)) && (OS_INTERCORE_ACCESS == STD_ON))
SpinlockIdType LulCSpinLckId;
#endif
```

### After
```xtend
«IF (((module.osOS.osStatus.toString.equals("EXTENDED")) || (OsDatabase._Db_IsIntNonTask)) && (OsDatabase._Db_InterCorAces))»
SpinlockIdType LulCSpinLckId;
«ENDIF»
```

---

## Example 9: Inline Function Declaration

### Before
```c
#if (OS_PRETASK_HOOK == STD_OFF)
#define Os_PreTaskHook(LpCoreState)
#endif

#if (OS_POSTTASK_HOOK == STD_OFF)
#define Os_PostTaskHook(LpCoreState)
#endif
```

### After
```xtend
«IF !module.osOS.osHooks.osPreTaskHook»
#define Os_PreTaskHook(LpCoreState)
«ENDIF»

«IF !module.osOS.osHooks.osPostTaskHook»
#define Os_PostTaskHook(LpCoreState)
«ENDIF»
```

**Note:** `== STD_OFF` becomes `!` (logical NOT)

---

## Example 10: Multiple Activation Count Checks

### Before
```c
#if (OS_MAX_ACTIVATION_COUNT > OS_PRE_ONE)
/* Update link-list index */
LpStaticTask->pTask->ddLinkIdx++;

if (LpStaticTask->pTask->ddLinkIdx == (TaskType)(LpStaticTask->ddMaxActivateCount))
{
  LpStaticTask->pTask->ddLinkIdx = (TaskType)OS_ZERO;
}

return (&(LpStaticTask->pLinkTask[(LpStaticTask->pTask->ddLinkIdx)]));
#else
return (LpStaticTask->pLinkTask);
#endif
```

### After
```xtend
«IF (OsDatabase._Db_MaxTskActivationCount > 1)»
/* Update link-list index */
LpStaticTask->pTask->ddLinkIdx++;

if (LpStaticTask->pTask->ddLinkIdx == (TaskType)(LpStaticTask->ddMaxActivateCount))
{
  LpStaticTask->pTask->ddLinkIdx = (TaskType)OS_ZERO;
}

return (&(LpStaticTask->pLinkTask[(LpStaticTask->pTask->ddLinkIdx)]));
«ELSE»
return (LpStaticTask->pLinkTask);
«ENDIF»
```

---

## Decision Logic: Convert or Preserve?

```
IF #if is immediately followed by #error
  → PRESERVE (keep as preprocessor directive)
  
ELSE IF #if contains conditional code/includes/functions
  → CONVERT to «IF»
  
NESTED CASE:
  IF outer #if wraps #error blocks
    → CONVERT outer to «IF»
    → PRESERVE inner #if...#error...#endif
```

### Visual Decision Tree

```
┌─────────────────┐
│   Found #if     │
└────────┬────────┘
         │
         ▼
    ┌────────────┐
    │ Next line  │◄─── Check next non-comment line
    │ is #error? │
    └─────┬──────┘
          │
    ┌─────┴──────┐
    │            │
   Yes          No
    │            │
    ▼            ▼
┌───────┐    ┌────────┐
│PRESERVE│    │CONVERT │
│  AS-IS │    │ TO «IF»│
└───────┘    └────────┘
```

---

## Summary of Patterns

| Pattern | Action | Reason |
|---------|--------|--------|
| `#if...#error...#endif` | **PRESERVE** | Compile-time validation |
| `#if...{code}...#endif` | **CONVERT** | Runtime conditional |
| `#if...#if...#error...#endif...#endif` | **MIXED** | Outer→«IF», Inner→preserve |
| `#if (MACRO == STD_ON)` | **CONVERT** | Runtime feature toggle |
| `#if (VERSION != VERSION)` | **PRESERVE** | Build-time version check |
| `#else` | **CONVERT** | Part of runtime conditional |
| `#elif` | **CONVERT** | Part of runtime conditional |

---

**Ready to see these conversions in action?** Use `@PreprocessorToXtend` in VS Code!
