### Short info
Last updated: `23.02.2022`  
Version: `1.0.0`  
Available from version: `0.0.1-SNAPSHOT`  
Available for minecraft version: `1.13`-`1.18.1` (tested every major version)  

## Description
Remember "Tree Capitator" Plugin/Datapack? Tired of it "broken" mechanics? Or just want leaves to decay and not destroy?  
This will help you. Here you have not only a simple "Fast Leaf Decay" functionality. You can also configure how you want it to behave.

# Usage
## Changing in config
**Warning:**_Before changing something in config file, make sure your server is off. Otherwise, on reboot/reload, all your changes will be overwritten with server data._  
If you want to change configuration from the config file, you are looking for those three lines in `config.yml`:
* `hctp-fldecay-enabled` `[true/false]` - If true - 'Fast Leaf Decay' section will be enabled and working
* `hctp-fldecay-delay` `[number]` - Default `1`. How much time (`seconds`) you want to wait before leaves start decaying (This not prevents the standard decay mechanic).
* `hctp-fldecay-time` `[number]` - Default `7`. How much time (`seconds`) you want for leaves to decay.
## Changing by command
To be able of changing this part of plugin from the server commands you must be an Server operator (OP)  
All the commands available in `/hctp fldecay` section:
* `/hctp fldecay delayTime [<time>] [-temporary]` - Set delay time from when to start decaying. (`temporary` flag means that it will not be saved in config)
* `/hctp fldecay decayTime [<time>] [-temporary]` - Set decay time which shows how much time leaves is decaying. (`temporary` flag means that it will not be saved in config) 
* `/hctp fldecay disable [-temporary]` - Set this section as not operational. (`temporary` flag means that it will not be saved in config)
* `/hctp fldecay enable [-temporary]`  - Set this section as operational. (`temporary` flag means that it will not be saved in config)
* `/hctp fldecay restore` - Restores all saved data from config.
