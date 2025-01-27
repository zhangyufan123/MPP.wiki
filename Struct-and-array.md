## MPI_Type_create_struct
参数：
```c
int count;                  // 结构体字段的数量
int blocklengths[];         // 每个字段的长度数组
MPI_Aint displacements[];   // 每个字段的偏移量数组（以字节为单位）
MPI_Datatype types[];       // 每个字段的数据类型数组
MPI_Datatype *newtype;      // 新数据类型的句柄
```
功能：创建具有不同类型和间隔的复杂结构体类型。
用法：
```c
int blocklengths[3] = {1, 1, 1};
MPI_Aint displacements[3] = {0, sizeof(int), sizeof(int) + sizeof(float)};
MPI_Datatype types[3] = {MPI_INT, MPI_FLOAT, MPI_DOUBLE};
MPI_Datatype newtype;
MPI_Type_create_struct(3, blocklengths, displacements, types, &newtype);
MPI_Type_commit(&newtype);
```
## MPI_Type_create_subarray
参数：
```c
int ndims;                  // 维度的数量
int sizes[];                // 全局数组的维度大小
int subsizes[];             // 子数组的维度大小
int starts[];               // 子数组在每个维度的起始位置
int order;                  // 存储顺序（MPI_ORDER_C 或 MPI_ORDER_FORTRAN）
MPI_Datatype oldtype;       // 基础数据类型
MPI_Datatype *newtype;      // 新数据类型的句柄
```
功能：创建子数组类型。
用法：
```c
int sizes[2] = {10, 10};
int subsizes[2] = {5, 5};
int starts[2] = {0, 0};
MPI_Datatype newtype;
MPI_Type_create_subarray(2, sizes, subsizes, starts, MPI_ORDER_C, MPI_INT, &newtype);
MPI_Type_commit(&newtype);
```
## MPI_Type_create_darray
参数：
```c
int size;                   // 总进程数量
int rank;                   // 当前进程的编号
int ndims;                  // 维度的数量
int gsizes[];               // 全局数组的维度大小
int distribs[];             // 每个维度的分布方式
int dargs[];                // 分布参数
int psizes[];               // 进程拓扑的维度大小
int order;                  // 存储顺序
MPI_Datatype oldtype;       // 基础数据类型
MPI_Datatype *newtype;      // 新数据类型的句柄
```
功能：创建分布式数组类型。
用法：
```c
int gsizes[2] = {100, 100};
int distribs[2] = {MPI_DISTRIBUTE_BLOCK, MPI_DISTRIBUTE_BLOCK};
int dargs[2] = {MPI_DISTRIBUTE_DFLT_DARG, MPI_DISTRIBUTE_DFLT_DARG};
int psizes[2] = {2, 2};
MPI_Datatype newtype;
MPI_Type_create_darray(4, 0, 2, gsizes, distribs, dargs, psizes, MPI_ORDER_C, MPI_INT, &newtype);
MPI_Type_commit(&newtype);
```