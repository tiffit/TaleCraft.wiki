Click [here](http://talecraft.wikia.com/wiki/Talecraft_Wiki) for the official TaleCraft wiki!

This wiki here is for scripting and can be used to easily find all methods and fields for classes.

If the script is ran from a block then you will be able to use the block's position ([MutableBlockPos](https://github.com/tiffit/TaleCraft/wiki/MutableBlockPos)), and world ([WorldObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/WorldObjectWrapper)).

If the script is ran from an NPC every tick then you will be able to use the NPC's position ([MutableBlockPos](https://github.com/tiffit/TaleCraft/wiki/MutableBlockPos)), world ([WorldObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/WorldObjectWrapper)), and the npc itself (NPCObjectWrapper).

If the script is ran from an NPC upon interaction you will be able to use everything from above as well as being able to use the player than interacted (PlayerObjectWrapper), and the itemstack that was used to interact (ItemStackObjectWrapper).

If the script was ran from none of the above, then you will only be able to use the world in which the script was executed in ([WorldObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/WorldObjectWrapper)).