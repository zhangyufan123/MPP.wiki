一将二维数组的每一列分配给每一个进程为例。

在用 MPI_Scatter 发送自定义派生类型（MPI_Type_vector）时，MPI 默认会按照该派生类型的“Extent”（跨距）来为各个目标进程计算在发送缓冲区中的起始偏移；而仅仅用 MPI_Type_vector 得到的派生类型，其默认 extent 并不等于“一个列向量”的大小。

### 派生类型的 Extent 问题
当我们使用 MPI_Type_vector 创建“列向量”类型时，MPI 会为这个新类型计算一个默认的 lower bound (LB) 和 upper bound (UB)，从而得到它的 extent = UB - LB。对于下面的调用：
```c
MPI_Type_vector(row_count, 1, column_count, MPI_INT, &EPCC_MPI_COLUMN);
row_count = 5
blocklength = 1
stride = column_count = 4
```
这意味着：
第 0 个块（block）起始于偏移 0（以 MPI_INT 为基本单位，下同）。
第 1 个块起始于偏移 4.
第 2 个块起始于偏移 8.
第 3 个块起始于偏移 12.
第 4 个块起始于偏移 16.
因此，第五个块（offset=16）再加上它本身 blocklength=1 个 int 后，会到达 16+1=17 这个边界，也就决定了 该类型的 upper bound 是 17（单位是 “个 int”），而 lower bound 是 0。
所以 extent = 17 - 0 = 17 (个 int) = 17 * sizeof(int)。

为什么这个 extent 会带来问题？
MPI_Scatter 里如果指定：
```c
MPI_Scatter(sendbuf, 1, EPCC_MPI_COLUMN, recvbuf, ...);
```
MPI 会这样理解：对第 k 个目标进程，要从 `sendbuf + k * extent(EPCC_MPI_COLUMN)` 的位置去取 一个 EPCC_MPI_COLUMN 类型的数据并发送给它。也就是说：

rank=0 进程从偏移 0 * 17 = 0 的位置拿数据
rank=1 进程从偏移 1 * 17 = 17 的位置拿数据
rank=2 进程从偏移 2 * 17 = 34 的位置拿数据
rank=3 进程从偏移 3 * 17 = 51 的位置拿数据

可是我们真正期望的是：
rank=0 进程从偏移 0 的位置拿到第 0 列
rank=1 进程从偏移 1 的位置拿到第 1 列
rank=2 进程从偏移 2 的位置拿到第 2 列
rank=3 进程从偏移 3 的位置拿到第 3 列
可见二者差距巨大，导致后面几个进程读到了无效（越界或混乱）的内存，出现乱七八糟的输出。

### 解决思路
一般有两种主流做法来正确发送“列”数据：

使用 MPI_Type_create_resized 调整 extent
先用 MPI_Type_vector 获得列向量的“实质块布局”，再用 MPI_Type_create_resized 把它的 extent 显式设为一个 sizeof(int)，这样对每个进程再乘以进程号时，就能把下一列的起始偏移设置成 +1 而不是 +17。

也就是将“列”的布局保留，但把派生类型的 extent 人为缩短到只对应 1 个 int 的大小，这样 MPI 才会认为：给第 k 个进程发一个该类型的单元时，需要从发送缓冲区 sendbuf + k（而不是 sendbuf + 17k）的位置开始拿。
使用 MPI_Scatterv / MPI_Gatherv
在实际编程中，遇到这种“矩阵按列发送”的场合，往往更直接的办法是使用 MPI_Scatterv，通过 sendcounts[] 和 displs[]（即每列数据在缓冲区中起始位置的显式偏移）来指定每个进程应该拿取多少数据、从何处开始拿。
```c
// 每个进程都要收 row_count 个int
int sendcounts[4] = { row_count, row_count, row_count, row_count }; 
int displs[4]    = { 0, 1, 2, 3 }; // 每列的起始偏移（单位：int）

MPI_Scatterv(
    buffer, sendcounts, displs, MPI_INT,    // root 发送
    column, row_count,   MPI_INT,           // 接收端类型
    ROOT_MPI_PROCESS_RANK, MPI_COMM_WORLD
);
这样做往往更直观，也不用和 MPI_Type_vector / MPI_Type_resized 打太多交道。
```
### 代码示例（使用 MPI_Type_create_resized）
```c
MPI_Datatype EPCC_MPI_COLUMN;

void EPCC_create_MPI_datatype(int row_count, int column_count)
{
    // 1) 先创建"列向量"布局
    MPI_Datatype temp_type;
    MPI_Type_vector(row_count, 1, column_count, MPI_INT, &temp_type);

    // 2) 再用 MPI_Type_create_resized 调整其 Extent
    MPI_Aint lb, extent;
    lb = 0;                  // Lower bound = 0
    extent = sizeof(int);    // 把每次类型重复的跨距设为sizeof(int)，
                             // 这样在 Scatter 时，
                             // rank=1就会从sendbuf+1*sizeof(int)的位置取数据
    MPI_Datatype resized_type;
    MPI_Type_create_resized(temp_type, lb, extent, &resized_type);

    MPI_Type_commit(&resized_type);
    MPI_Type_free(&temp_type);

    EPCC_MPI_COLUMN = resized_type;
}
```
这样一来，MPI_Scatter(buffer, 1, EPCC_MPI_COLUMN, column, ...) 就会按列分发正确的数据。

### 总结
出现随机/垃圾数据的原因：缺省的“列向量”类型的 extent 大于我们真正的一列宽度，导致 MPI_Scatter 为后续进程计算的发送起始地址与期望不符，读到了错误内存区域。
解决方法通常有：
使用 MPI_Type_create_resized 正确设置 extent，使得“列”类型在重复时正好只偏移 1 个 int 的大小。
使用 MPI_Scatterv / MPI_Gatherv，通过显式指定不同行/列的起始偏移来分发或收集数据。
这是 MPI 中一个非常常见的“陷阱”：“类型布局” 与 “类型 extent” 是两码事，必须谨慎对待。