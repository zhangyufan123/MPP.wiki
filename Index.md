## MPI_Type_indexed
参数：
```c
int count;                  // 块的数量
int blocklengths[];         // 每块的长度数组
int displacements[];        // 每块的起始位置数组（以元素为单位）
MPI_Datatype oldtype;       // 基础数据类型
MPI_Datatype *newtype;      // 新数据类型的句柄
```
功能：创建具有任意间隔的块型数据类型。
用法：
```c
int blocklengths[3] = {2, 3, 1};
int displacements[3] = {0, 5, 10};
MPI_Datatype newtype;
MPI_Type_indexed(3, blocklengths, displacements, MPI_INT, &newtype);
MPI_Type_commit(&newtype);
```
## MPI_Type_create_hindexed
参数：
```c
int count;                  // 块的数量
int blocklengths[];         // 每块的长度数组
MPI_Aint displacements[];   // 每块的起始位置数组（以字节为单位）
MPI_Datatype oldtype;       // 基础数据类型
MPI_Datatype *newtype;      // 新数据类型的句柄
```
功能：与 MPI_Type_indexed 类似，但偏移量以字节为单位。
用法：
```c
int blocklengths[3] = {2, 3, 1};
MPI_Aint displacements[3] = {0, 20, 40};
MPI_Datatype newtype;
MPI_Type_create_hindexed(3, blocklengths, displacements, MPI_INT, &newtype);
MPI_Type_commit(&newtype);
```
## MPI_Type_create_indexed_block
参数：
```c
int count;                  // 块的数量
int blocklength;            // 每块的长度（固定）
int displacements[];        // 每块的起始位置数组（以元素为单位）
MPI_Datatype oldtype;       // 基础数据类型
MPI_Datatype *newtype;      // 新数据类型的句柄
```
功能：创建等长块但间隔不固定的数据类型。
用法：
```c
int displacements[3] = {0, 5, 10};
MPI_Datatype newtype;
MPI_Type_create_indexed_block(3, 2, displacements, MPI_INT, &newtype);
MPI_Type_commit(&newtype);
```
## MPI_Type_create_hindexed_block
MPI_Type_create_hindexed_block 是一个 MPI 数据类型构造函数，用于创建间隔相等但块大小固定的派生数据类型，特别适用于需要处理非连续内存布局的场景。与 MPI_Type_create_indexed_block 类似，但偏移量（displacement）以字节为单位而非以元素为单位。

函数原型
```c
int MPI_Type_create_hindexed_block(
    int count,               // 块的数量
    int blocklength,         // 每块的元素数量
    const MPI_Aint array_of_displacements[], // 每块的起始字节偏移
    MPI_Datatype oldtype,    // 基础数据类型
    MPI_Datatype *newtype    // 新派生数据类型
);
```