AIYA supports swapping between any number of models/checkpoints you have loaded into your Web UI.


On first launch, AIYA will generate a models.csv in its resources folder with a default dummy value, looking like this:
```
display_name|model_full_name|activator_token
Default||
```
This file can be left as-is if not using any model swapping. AIYA will simply take "Default" as whichever current model is loaded into the Web UI.

Adding models
-----
If you'd like to add more models/checkpoints, replace the default value and add lines following the header format: `display_name|model_full_name|activator_token`

 - `display_name` is anything you want, except "Default".  
 - `model_full_name` is how it would appear in the Web UI. This includes folder names, if any. You may also use model name only (no file extension nor hash); just make sure it's a unique name.   
 - `activator_token` is any words a model may need to take effect. This can be blank, but remember to add a | separator afterward.

An example may look like:
```
display_name|model_full_name|activator_token
SD 1.5|v1-5-pruned-emaonly.ckpt [81761151]|
WD 1.3|subfolder\wd-v1-3-float32.ckpt [4470c325]|
MoDi 1|moDi-v1-pruned|Modern Disney style
```

If a model has multiple activator tokens, you can duplicate the line with each. For example, I have two entries for the same model here:
```
Pixel Sprites|publicPrompts-Pixel-Model.ckpt [916ea38c]|pixelsprite style
Pixel Scenes|publicPrompts-Pixel-Model.ckpt [916ea38c]|16bitscene style
```

Notes
-----
While AIYA can load any number of models as choices, Discord will only display the first 25 choices. If you're going over 25, consider a good display_name naming format so models not initially displayed don't get lost in the list.

In the Web UI, there is a setting named "Checkpoints to cache in RAM". If you have enough RAM, this value can be increased to speed up swapping.
