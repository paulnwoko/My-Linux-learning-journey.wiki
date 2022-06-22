
### Compiling a Single Source File
Instead of building the entire kernel, we can decide tobuild a driver or module or a single source file in the kernel. This is what i refer to as selective compilation.

Compiling a single source file: ``make filepath/filename.o``
For example to compile ``vimc-core.o``
```
make drivers/media/test-drivers/vimc/vimc-core.o
```
This produces the following output
```
  CALL    scripts/checksyscalls.s
  CALL    scripts/atomic/check-atomics.sh
  DESCEND objtool
  CC [M]  drivers/media/test-drivers/vimc/vimc-core.o
```

Compiling at the directory level, use ``make path`` path specifies the directory path. and all the files inside the directory will be built.
for example:

```
make drivers/media/test-drivers/vimc/
```
The output should look like this
```
  CALL    scripts/checksyscalls.sh
  CALL    scripts/atomic/check-atomics.sh  
  DESCEND objtool
  CC [M]  drivers/media/test-drivers/vimc/vimc-core.o
  CC [M]  drivers/media/test-drivers/vimc/vimc-common.o
  CC [M]  drivers/media/test-drivers/vimc/vimc-streamer.o
  CC [M]  drivers/media/test-drivers/vimc/vimc-capture.o
  CC [M]  drivers/media/test-drivers/vimc/vimc-debayer.o
  CC [M]  drivers/media/test-drivers/vimc/vimc-scaler.o
  CC [M]  drivers/media/test-drivers/vimc/vimc-sensor.o
  LD [M]  drivers/media/test-drivers/vimc/vimc.o
```

### Compiling as a Module
This method builds a driver as an external module. 
``make m=modulepath``

The following example builds the vimc driver as a module:

```
make M=drivers/media/test-drivers/vimc
```
```
  CC [M] drivers/media/test-drivers/vimc/vimc-core.o
  CC [M] drivers/media/test-drivers/vimc/vimc-common.o
  CC [M] drivers/media/test-drivers/vimc/vimc-streamer.o
  CC [M] drivers/media/test-drivers/vimc/vimc-capture.o
  CC [M] drivers/media/test-drivers/vimc/vimc-debayer.o
  CC [M] drivers/media/test-drivers/vimc/vimc-scaler.o
  CC [M] drivers/media/test-drivers/vimc/vimc-sensor.o
  LD [M] drivers/media/test-drivers/vimc/vimc.o
  Building modules, stage 2.
  MODPOST 1 modules
  CC drivers/media/test-drivers/vimc/vimc.mod.o
  LD [M] drivers/media/test-drivers/vimc/vimc.ko
```