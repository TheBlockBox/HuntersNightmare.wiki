Info: All commands need at least op level two to be executed except for the Transformation Texture command.
## Moon Phases
This command is for the moon phases in Minecraft.  
  
To get the current moon phase, use the command `/hdmoonphase get [worldid]`.  
To set the moon phase, use `/hdmoonphase add [worldid] [moon phases to skip]`.  
  
In both examples `[worldid]` and `[moon phases to skip]` are optional, `[moon phases to skip]` only works for `/hdmoonphase set`.
## Transformation
This command is used to get and set the player's current transformation. 
   
To get the current transformation, use the command `/hdtransformation get [player]`.  
To set the current transformation, use the command `/hdtransformation <transformation> [player]`.  
  
In both examples `[player]` is optional (when not set, the player executing the command will be affected).  
The transformation parameter, which you need in order to set the transformation, must be a valid transformation.
All currently available transformations (although not all working) with their transformation id are listed [here](https://github.com/TheGamingLord/HuntersDream/wiki/All-transformations).
## Transformation Level
This command is used to get and set the player's transformation xp.  
  
To set the current transformation xp, use the command `/hdtransformationlevel set value [player]` with `value` being the value to which the xp should be set.  
To add transformation xp to a player, use the command `/hdtransformationlevel add value [player]`.  
To remove transformation xp from a player, use the command `/hdtransformationlevel remove value [player]`.  
To get a player's transformation xp, you can use `/hdtransformationlevel remove 0 [player]` or `/hdtransformationlevel add 0 <player>`.  
    
In both examples `<player>` is optional (when not set, the player executing the command will be affected).  

## Transformation Texture
This command is used to get and set the player's transformation texture.  
  
To get the current texture index, use the command `/hdtransformationtexture get [player]`.  
To set the current texture index, use the command `/hdtransformationtexture <texture index> [player]`.  
  
In both examples `[player]` is optional (when not set, the player executing the command will be affected).  

## Ritual  
*For version 0.2.1 and above*  
This command is used to add or remove a ritual or remove all rituals from a player.  

To add a ritual to a player, use the command `/hdritual add <player> <ritual>`  
To remove a ritual from a player, use the command `/hdritual remove <player> <ritual>`  
To remove all rituals from a player, use the command `/hdritual clear <player>`  

We currently have no list of rituals, but you can get their names by clicking the `TAB` button while writing the command