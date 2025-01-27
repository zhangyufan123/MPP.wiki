## Contiguous

### MPI Type contiguous
参数：
```c
int count;           // 连续块的数量
MPI_Datatype oldtype; // 基础数据类型（如 MPI_INT、MPI_FLOAT）
MPI_Datatype *newtype; // 新数据类型的句柄
```
功能：创建包含连续 count 个 oldtype 的数据类型。
用法：
```c
MPI_Datatype newtype;
MPI_Type_contiguous(10, MPI_INT, &newtype);
MPI_Type_commit(&newtype);
```
