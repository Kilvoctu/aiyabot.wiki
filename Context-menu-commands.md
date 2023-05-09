Context menus are an additional way to perform certain commands. To access the context menu, right-click (or tap and hold on mobile) any message in Discord. Then in the menu pop-up, select Apps and the commands are located there.

## Download Batch
Use this command on outputs when the **batch** is more than 1. AIYA will quickly give you each image in the batch as an attachment. Do not use it on any other messages, as AIYA will simply not reply.

## Get Image Info
This command checks the message for any images compatible with Stable Diffusion. If it's successful then AIYA will try grab whichever information she can from the image and display in an embed. Here is an example:  
![image](https://user-images.githubusercontent.com/2993060/222271255-a3d69ce5-d29f-4027-bc4d-a25c5da926de.png)  
You will also get a **Command for copying** to try to generate the image again. **Get Image Info** isn't perfect, so the copy command may be missing information that would cause the output to be different from the image.

## Quick Upscale
This command provides a quick way to upscale images without needing to use the slash command. If there are multiple images in a message, only the first is selected.  
![image](https://user-images.githubusercontent.com/2993060/224181050-46cbf7a9-2433-4df2-8493-a14210411c18.png)  
There are no options to choose. The resize amount is set by the host, and the upscaler is the channel's default upscaler (or a general default if none is set).