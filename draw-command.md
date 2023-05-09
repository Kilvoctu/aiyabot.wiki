_This page is under construction.._

# /draw
The primary command for creating AI art. You'll use this for doing text-to-image and image-to-image commands. Here are each of the options.

## Prompt
This is where you'll start. Input the things you want to see in the output image.

## Negative prompt
Input things here to try to remove them from the output image.

## Data model
Allows selection from any configured models.

## Steps
The amount of iterations AIYA will go through before completing an image.

## Width
How wide the image will be.

## Height
How tall the image will be.

## Guidance scale
This is how closely AIYA will pay attention to your prompt. Higher = pays more attention. Lower = more freedom to let the model take over.

## Sampler
You can select from one of the sampling methods.

## Seed
This value serves as a basis the generated image. Using the seed can help reproduce the same image or similar images.

## Style
This will list the preset styles that have been configured. Styles are like packages of prompts, shortcuts to save on typing. To see what a style contains, click **Styles list** after using /info command.

## Facefix
Tries to fix faces in images using one of the selected available facefix AI models.

## High-res fix
When creating high-resolution images, sometimes undesired results appear (like duplicated anatomy). This tries to fix that by generating the image at a lower resolution (less prone to issues), then upscaling it. The options given are various upscaler models.

## CLIP skip
Some models perform better with different values of CLIP skip.

## Extra net
This can apply a hypernetwork or a LoRA model that can influence the generated image.  
The model's multiplier default is 0.85. To set a multiplier manually, select your desired extra net, then afterward add `:#` to the field where # is your desired multiplier. The multiplier is a value from 0.0 to 1.0, which determines how much effect the networks have on the model, where 1.0 is the maximum effect.  
For example, I have this extra net:  
![image](https://user-images.githubusercontent.com/2993060/224171613-f60031f1-43f2-4d3a-875d-82717032d740.png)  
To make the multiplier `1`, I'll go back in and edit the field like so:  
![image](https://user-images.githubusercontent.com/2993060/224171728-fe4d59a0-ae66-40c7-bd66-986612d5ab58.png)  
AIYA will say no options match my search, but it's okay. The extra net and multiplier gets reformatted on the backend. If any bad values are entered, such as letters, it will be set to default of 0.85.

To find out what extra nets are available, run the [/info command](https://github.com/Kilvoctu/aiyabot/wiki/Slash-commands#info) and check out **Hypernets** and **LoRAs**; these are combined into extra nets.

## Strength
Used for init_img/init_url. Higher value = AIYA is allowed more freedom to alter the source image.

## Init_img
This will take an image attachment as a starter point to generate an image. You can drag 'n' drop or upload an image file via this option.

## Init_url
Same as above, but instead this takes a URL address containing an image. This option will override **Init_img**, if you're using both for some reason.

## Batch
Batch allows generating multiple images at once using the same parameters. This single command controls both the batch count and the batch size. Do note that the host may impose limitations on the batch count/batch size for each Discord channel.  
#### Inputting Batch
- Batch count - Generates images one by one. This is slower, but usually more reliable.
- Batch size - Generates a group of images all at once. This is faster.

There are two ways to enter your batch value: manual, and automatic
- Manual - To enter your batch manually, you input the amount for both batch size and batch count in the field; the batch format is `count,size` (you may also use a `.` as a separator). Example:  
![image](https://user-images.githubusercontent.com/2993060/220869042-81c86d93-99ab-497b-93dc-8447810e6881.png)  
This will place in queue two groups of four images, for a total of eight images.

- Automatic - This is a simpler way to set the batch and is generally recommended. For automatic, you only need to input one number: your desired number of images. AIYA will then try her best to generate that many pictures using the highest batch size. Example:  
![image](https://user-images.githubusercontent.com/2993060/220870627-9ac0c57a-8df6-474f-84be-82307975afe5.png)  
In this example, the channel has a batch count limit of `6` and a batch size limit of `3`. Let's see how she divides my request:  
![image](https://user-images.githubusercontent.com/2993060/220871854-1fce82ff-fd4c-4269-b4c5-afdee1503aaa.png) Wowee  
The algorithm is not perfect, however. Now what if I ask for `7` images:  
![image](https://user-images.githubusercontent.com/2993060/220872603-3589a74d-d487-4b67-a5fe-85c3bb256996.png)  
The result is less than ideal (though with this example's limits there is no way to make a batch of `7`, anyway).
#### Batch output  
When doing your batch of images, you'll get them in a pre-formatted grid. The reason for this is to avoid how Discord cuts off parts of the image when it does grids. The row of buttons are limited in their scope in that they only know about the overall generation request, not any specific image in the output. To interact with a specific image there are dropdown menus:  
![image](https://github.com/Kilvoctu/aiyabot/assets/2993060/8ab27dcb-4f03-4f13-b259-6d787ae343eb)  
This will allow you to grab or upscale an image or set of images from the grid. To use the dropdown menu, open it and select each image number you want. Then when you're done, close the menu and AIYA will perform the request.  
For grabbing batch images after the fact, please refer to the [**/info** command](https://github.com/Kilvoctu/aiyabot/wiki/Slash-commands#batch-images).