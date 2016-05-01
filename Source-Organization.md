Document from: http://www.freertos.org/a00017.html


## Source
Three files
* `tasks.c`, `queue.c` and `list.c`
* in `FreeRTOS/Source` directory

Two additional files
* `timers.c` and `croutine.c`

Architecture specific RTOS code
* in `FreeRTOS/Source/Portable/[compiler]/[architecture]`

Memory management
* `heap_x.c`
* in `FreeRTOS/Source/portable/MemMang`

### Demo
* The majority of the demo application code 
  * is common to all ports and 
  * is contained in the `FreeRTOS/Demo/Common/Minimal`
