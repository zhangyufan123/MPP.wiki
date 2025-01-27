## MPI_Type_vector
参数：
```c
int count;           // 块的数量
int blocklength;     // 每块的长度
int stride;          // 块之间的间隔（以元素为单位）
MPI_Datatype oldtype; // 基础数据类型
MPI_Datatype *newtype; // 新数据类型的句柄
```
功能：创建一个定距的块型向量类型。
用法：
```c
MPI_Datatype newtype;
MPI_Type_vector(5, 2, 3, MPI_INT, &newtype);
MPI_Type_commit(&newtype);
```
## MPI_Type_hvector
参数：
```c
int count;           // 块的数量
int blocklength;     // 每块的长度
MPI_Aint stride;     // 块之间的间隔（以字节为单位）
MPI_Datatype oldtype; // 基础数据类型
MPI_Datatype *newtype; // 新数据类型的句柄
```
功能：与 MPI_Type_vector 类似，但 stride 是以字节为单位。
用法：
```c
MPI_Datatype newtype;
MPI_Type_hvector(5, 2, 12, MPI_INT, &newtype);
MPI_Type_commit(&newtype);
```