## **The following fields are available:**
int x;

int y;

int z;
___
## **The following methods are available:**
int getX();

int getY();

int getZ();

BlockPos crossProduct(Vec3i vec);

int x();

int y();

int z();

Vec3i cross(Vec3i vec);

void set(int x2, int y2, int z2);

void set(BlockPos pos);

void __add(BlockPos pos);

void __sub(BlockPos pos);

**Note:** This class extends BlockPos and all methods and fields from BlockPos and any class that BlockPos extends are not shown here.
___
The MutableBlockPos class can be found [here](https://github.com/tiffit/TaleCraft/blob/master/src/main/java/de/longor/talecraft/util/MutableBlockPos.java).