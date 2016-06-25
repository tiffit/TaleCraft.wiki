**The WorldObjectWrapper does not contain any accessible fields.**
___
## **The following methods are available:**
World internal();

List\<String\> getOwnPropertyNames();

[EntityObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/EntityObjectWrapper) newEntity(String identifier);

[EntityObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/EntityObjectWrapper) newEntity([CompoundTagWrapper](https://github.com/tiffit/TaleCraft/wiki/CompoundTagWrapper) nbt);

[EntityObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/EntityObjectWrapper) newEntity(String identifier,[CompoundTagWrapper](https://github.com/tiffit/TaleCraft/wiki/CompoundTagWrapper) nbt);

Object eval(String script);

int command(String command);

List\<[EntityObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/EntityObjectWrapper) \> getEntities(String selector);

[EntityObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/EntityObjectWrapper) getEntity(String selector);

List\<[EntityObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/EntityObjectWrapper) \> getEntitiesByName(String name);

[EntityObjectWrapper](https://github.com/tiffit/TaleCraft/wiki/EntityObjectWrapper) getEntityByName(String name);

BlockStateObjectWrapper getBlockState(int x, int y, int z);

BlockStateObjectWrapper getBlockState([MutableBlockPos](https://github.com/tiffit/TaleCraft/wiki/MutableBlockPos) pos);

BlockStateObjectWrapper getBlockState(BlockPos pos);

BlockObjectWrapper getBlock(int x, int y, int z);

BlockObjectWrapper getBlock([MutableBlockPos](https://github.com/tiffit/TaleCraft/wiki/MutableBlockPos) pos);

BlockObjectWrapper getBlock(BlockPos pos);

void setBlock(BlockPos pos, String type);

void setBlock(BlockPos pos, IBlockState blockState);

void setBlock([MutableBlockPos](https://github.com/tiffit/TaleCraft/wiki/MutableBlockPos) pos, IBlockState blockState);

void setBlock([MutableBlockPos](https://github.com/tiffit/TaleCraft/wiki/MutableBlockPos) pos, BlockObjectWrapper blockObjectWrapper);

void setBlock([MutableBlockPos](https://github.com/tiffit/TaleCraft/wiki/MutableBlockPos) pos, BlockStateObjectWrapper blockStateObjectWrapper);

void setBlock(int x, int y, int z, String type);

void setBlock(int x, int y, int z, IBlockState blockState);

void setBlock(int x, int y, int z, BlockObjectWrapper blockObjectWrapper);

void setBlock(int x, int y, int z, BlockStateObjectWrapper blockStateObjectWrapper);

float getBrightness(int x, int y, int z);

float getBrightness([MutableBlockPos](https://github.com/tiffit/TaleCraft/wiki/MutableBlockPos) pos);

float getBrightness(BlockPos pos);

ScoreboardObjectWrapper getScoreboard();

void setTime(long time);

long getTime();

long getTotalTime();

long getSeed();

GameRulesObjectWrapper getGameRules();

WorldBorderObjectWrapper getWorldBorder();

[CompoundTagWrapper](https://github.com/tiffit/TaleCraft/wiki/CompoundTagWrapper) getData();
___
The WorldObjectWrapper class can be found [here](https://github.com/tiffit/TaleCraft/blob/master/src/main/java/de/longor/talecraft/script/wrappers/world/WorldObjectWrapper.java).