**The CompoundTagWrapper class does not contain any accessible fields.**
___
## **The following methods are available:**
NBTTagCompound internal();

List\<String\> getOwnPropertyNames();

[CompoundTagWrapper](https://github.com/tiffit/TaleCraft/wiki/CompoundTagWrapper) clone();

boolean hasKey(String key);

void setByte(String name, byte value);

void setShort(String name, short value);

void setInteger(String name, int value);

void setLong(String name, long value);

void setFloat(String name, float value);

void setDouble(String name, double value);

void setCompound(String name, [CompoundTagWrapper](https://github.com/tiffit/TaleCraft/wiki/CompoundTagWrapper) wrap);

Set\<String\> getKeySet();

byte getByte(String name);

short getShort(String name);

int getInteger(String name);

long getLong(String name);

float getFloat(String name);

double getDouble(String name);

String getString(String name);

[CompoundTagWrapper](https://github.com/tiffit/TaleCraft/wiki/CompoundTagWrapper) copy();

[CompoundTagWrapper](https://github.com/tiffit/TaleCraft/wiki/CompoundTagWrapper) getCompound(String name);
___
The CompoundTagWrapper class can be found [here](https://github.com/tiffit/TaleCraft/blob/master/src/main/java/de/longor/talecraft/script/wrappers/nbt/CompoundTagWrapper.java).