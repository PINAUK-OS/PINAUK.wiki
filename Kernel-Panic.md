## What's this?
This is a function of the kernel that, in case of failure, displays an error message and halts the machine.

There are currently several error codes implemented:
| Number | Error code | Description | Wiki page (if available at the moment) | Remarks |
| --- | --- | --- | --- | --- |
| 0x00000001 | CRITICAL_FILE_NOT_FOUND | A critical file wasn't found | [0x00000001 – CRITICAL_FILE_NOT_FOUND](https://github.com/PINAUK-OS/PINAUK/wiki/0x00000001-–-CRITICAL_FILE_NOT_FOUND) |
| 0x00000002 | GOP_INIT_FAILED | The GOP (UEFI's Graphics Output Protocol) initialisation has failed for some reason | Not available at the moment |
| 0x00000003 | EXITBOOTSERVICES_MEMORYMAP_LIKELY_CHANGED | While trying to ExitBootServices, "status" was "EFI_ERROR", which indicates that the memory map was likely changed | Not available at the moment | Unused currently since the OS operates only in BootServices |

