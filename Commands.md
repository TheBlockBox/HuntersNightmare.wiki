Info: All commands except for the Transformation Texture command need at least op level two to be executed.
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
The transformation parameter, which you need in order to set the transformation, must be a valid registry name of a transformation.
All currently available transformations (although not all working) with their registry names are listed [here](https://github.com/TheGamingLord/HuntersDream/wiki/All-transformations).
## Skill
This command is used to get and change the player's skills. 
  
To add a skill to a player, use the command `/hdskill add <player> <skill>`.  
To remove a skill from a player, use the command `/hdskill remove <player> <skill>`.  
To remove all skills from a player, use the command `/hdskill clear [player]`.  
To get a player's transformation skills, you can use `/hdskill list [player]`.  

In both examples `[player]` is optional (when not set, the player executing the command will be affected), while `<player>` is mandatory.  
The skill parameter, which you need in order to add or remove a skill, must be a valid registry name of an existing skill.

## Transformation Texture
This command is used to get and set the player's transformation texture.  
  
To get the current texture index, use the command `/hdtransformationtexture get [player]`.  
To set the current texture index, use the command `/hdtransformationtexture <texture index> [player]`.  
  
In both examples `[player]` is optional (when not set, the player executing the command will be affected).