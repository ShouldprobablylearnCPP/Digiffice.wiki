# BUGS

# Active

## 🟩 Minor

## 🟨 Moderate

## 🟧 Concerning

## 🟥 Critical

# Fixed

## 🟩 Minor

## 🟨 Moderate

## 🟧 Concerning

### BUG-CON-19092026-1
This is a bug that causes memory leaks. This seems to have started in recent builds (recent as of 19/9/2026) and seems to occur whenever a user loads page elements. The root of the issue has not been found, but during a diagnostic session there were thousands of memory allocations to this specific byte array: System.byte[6438]

Update 21/9/2026:
The root of the issue has been identified - when calling Control.controls.clear() the controls are not disposed of, leading to residual memory usage. This has also brought to light the high memory usage for certain controls, so later down the line (likely beta) that is something that needs to be considered.

Update 23/9/2026:
The root cause wasn't the same root cause I though it was - at least I think. Turns out, the whole project is filled with memory leaks! I suspect the one causing the most issues are the Dialogs used - they are not disposed of properly. It is likely this bug will enter some contained state because lots of the project needs to be updated.

Update 21/10/2026:
Many things hadn't been disposed of properly, but now it's been fixed.

Origin: Allnote.

Last update: 23/9/2026.

## 🟥 Critical