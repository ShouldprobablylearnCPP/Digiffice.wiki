# BUGS

# Active

## 🟩 Minor

## 🟨 Moderate

## 🟧 Concerning

### BUG-CON-19092026-1
This is a bug that causes memory leaks. This seems to have started in recent builds (recent as of 19/9/2026) and seems to occur whenever a user loads page elements. The root of the issue has not been found, but during a diagnostic session there were thousands of memory allocations to this specific byte array: System.byte[6438]

Update 21/9/2026:
The root of the issue has been identified - when calling Control.controls.clear() the controls are not disposed of, leading to residual memory usage. This has also brought to light the high memory usage for certain controls, so later down the line (likely beta) that is something that needs to be considered.

Update 22/9/2026:
The root has been unidentified. This is going to take a while.

Origin: Allnote.

Last update: 21/9/2026.

## 🟥 Critical

# Fixed

## 🟩 Minor

## 🟨 Moderate

## 🟧 Concerning

## 🟥 Critical