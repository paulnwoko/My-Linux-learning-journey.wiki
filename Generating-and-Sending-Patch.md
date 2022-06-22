## Generating Patches

So let's generate a patch for the driver I modified previously. But we run ``checkpatch.pl`` script to see if there is any errors and/or warnings in my coding style an address it. This is to ensure my coding is in line with the Linux kernel coding style. 

Next thing is to test and commit your changes.

To commit all modified files, run:
```
git commit -a
```
If you have changes that belong in separate patches, run:
```
git commit <filenames>
```
write a commit message. To learn more on how to write a good commit message please read [How to Write a Git Commit Message](https://chris.beams.io/posts/git-commit/) for tips on writing good commit messages.

Now, run the commit and add a commit message. After committing the change, generate the patch running the following command:
```
git format-patch -1 <commit ID>
```
This will generate a patch file in the kernel source root directory.

### Sending a patch to mailing list
We send a Patch for review to the maintainers and wait for at least one week for a response

The ``get_maintainer.pl`` script tells you whom to send the patch to. Patches are sent to maintainers, commit signers, supporters, and all the mailing list in the ``get_maintainer.pl’s`` o​​​​​​​utput.

Run the ``get_maintainer.pl`` script on your changes.​
```
scripts/get_maintainer.pl drivers/media/usb/uvc/uvc_driver.c
``` 
You will get the following response from the teminal
```
Laurent Pinchart <laurent.pinchart@ideasonboard.com> (maintainer:USB VIDEO CLASS)
Mauro Carvalho Chehab <mchehab@kernel.org> (maintainer:MEDIA INPUT INFRASTRUCTURE (V4L/DVB))
linux-media@vger.kernel.org (open list:USB VIDEO CLASS)
linux-kernel@vger.kernel.org (open list)
```

Now that you have seen the mailing list to send your patch to, run the following command:
```
git format-patch -1 <commit ID> --to=laurent.pinchart@ideasonboard.com --to=mchehab@kernel.org --cc=linux-media@vger.kernel.org --cc=linux-kernel@vger.kernel.org
```
This will generate a patch. You can send this patch using:
```
git send-email <patch_file>
```

For more about submitting patches please read [Submitting patches: the essential guide to getting your code into the kernel](https://www.kernel.org/doc/html/latest/process/submitting-patches.html#submitting-patches-the-essential-guide-to-getting-your-code-into-the-kernel) document.