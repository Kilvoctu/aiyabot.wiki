This list provides solutions to problems that you may have when using AIYA. I'll try to keep it updated with what I can think of.

## how do I add multiple hypernets/LoRAs
I've not yet found a way to reasonably implement this into AIYA, but these "extra networks" can be manually added to a prompt using the special syntax for each. Here's the format:  
- `<hypernet:name:multiplier>`
- `<lora:name:multiplier>`   

The names can be found by referencing /info command, where each hypernet and LoRA (and more) are listed.  
The multiplier is a value from 0.0 to 1.0, which determines how much effect the networks have on the model, where 1.0 is the maximum effect.