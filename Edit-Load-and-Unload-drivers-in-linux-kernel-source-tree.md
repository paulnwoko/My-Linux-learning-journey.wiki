## Edit Load and Unload drivers in linux kernel source tree
Here i will described how to edit a driver, reconfigure a driver as either buit-in module or as loadable module, recompiling and installing the kernel with out reboot


### Finding and modifying a driver:

search for the driver you wish to modify. I'm modifying the uvcvideo driver. uvcvideo is a USB Video Class (UVC) media driver for video input devices, such as webcams. It supports webcams on laptops. To see modules currently loaded on your system, run the command ``lsmod`` on your terminal


next thing to do is to locate the drivers .c and .h in the kernel repository. you can use ``git grep`` to find it.
so run: 
```
        git grep uvcvideo -- '*Makefile'
```
	
you will see the path to the ``.c`` and ``.h`` files in the result which is this ``drivers/media/usb/uvc/`` in my case

view files in the directory with:
```
	ls drivers/media/usb/uvc/
```


The dirver i'm looking for is ``uvc_driver.c`` so I'll open it with nano text editor.
```
	nano drivers/media/usb/uvc/uvc_driver.c
```
	
press ``ctrl+w`` to search for a probe function ``_probe``. inside the function put the following C statement
```
   printk(KERN INFO "changed uvcvideo driver")

 or 

   pr_info("changed uvcvideo driver")
``` 
This writes a message to the kernel log buffer, and we can see it by running ``dmesg``.

``dmesg`` logs the event that takes place in the kernel. so when we load a module, it will print a message to dmesg which indicates if the module was loaded successfully or not
save and exit your text editor.


### Configuring the driver as loadable module.

Set ``CONFIG_USB_VIDEO_CLASS`` in the .config file as show below and save it
```
        CONFIG_USB_VIDEO_CLASS=m
``` 


#### Recompile your kernel:
```
	time make -j4 ARCH=x86_64
```
I like timing my compilation, that's why i have ``time`` before ``make``. It's optional and can be omitted

Then install the modules:
```
	sudo make modules_install
```
		
Or compile and install the modules at the same time with:    
```
	make -j4 ARCH=x86_64 && sudo make modules_install
```

So because the driver was configured as module, we don't have to reboot to test it.
load the driver:
```
	sudo modprobe uvcvideo or sudo modprobe -r uvcvideo  
```
		
to ensure your driver got loaded run the kernel log message 
```
		dmesg|less 
```
then press ``/`` to enter search, and type "changed" and press enter. you should see ``"registered new interface driver uvcvideo
"`` and the printk string
you can as well use ``lsmod`` to list the currently loaded module on your system, you should see the driver name ``uvcvideo`` there

### Unloading the driver:
Run the command below
```
		sudo rmmod uvcvideo
```
Use ``dmesg|less`` to view the log message as done before and you should see ``"deregistered new interface driver uvcvideo"`` message
if you run ``lsmod`` you will notice that driver is no longer present


### configuring the driver as builtin module:
as builtin module the driver is loaded at boot time
In the ``.config`` file, set ``CONFIG_USB_VIDEO_CLASS`` as built-in as show below and save the file
```
	CONFIG_USB_VIDEO_CLASS=y
```

	
#### Recompile and install your kernel
```
		make -j4 ARCH=x86_64 && sudo make modules_install
```
Then reboot. 

use ``dmesg|less`` to see the kernel log message
or ``lsmod`` to see it in the list of loaded modules



### reference and learning resources

[Beginner's guide to linux kernel development(LFD103)](https://trainingportal.linuxfoundation.org/learn/course/a-beginners-guide-to-linux-kernel-development-lfd103/writing-your-first-kernel-patch/writing-your-first-kernel-patch?page=6)

[Kernel newbies](https://kernelnewbies.org/FirstKernelPatch)