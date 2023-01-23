/settings is one of AIYA's slash commands, but its use is mostly setup.


## /settings
Settings is used to set channel defaults for image generations.  
It's useful for bot maintainers to set different default parameters for different Discord channels, so users can prompt with less hassle.   
Since /settings could lead to undesired changes, it's recommended to limit its visiblity to trusted users via Apps -> Integrations in your Discord Server Settings.

All supported options from /draw can be set, except:
- **Prompt** (see [model swapping](https://github.com/Kilvoctu/aiyabot/wiki/Model-swapping) if you need per model prompts)
- **Seed**
- **Init_img**
- **Init_url**

Additional supported options:
- **Maximum step limit**
- **Maximum count limit**

In addition, there is a "**current_settings**" option for reviewing the channel defaults. This option doesn't ever need to be selected; it is set to show by default.

There is also a "**refresh**" option. What this option does is pull any changes to content from the Web UI and update each of AIYA's lists with the content changes. So if you're adding embeddings or hypernetworks or something to your Web UI, you can use this option and not need to restart AIYA. Refresh can also be used after making changes to the models.csv. After using refresh, review /settings as defaults may be reset.  
Note that when adding (or removing) content to the Web UI, you may need to reload or restart the Web UI. This is to update the API for AIYA to read from.