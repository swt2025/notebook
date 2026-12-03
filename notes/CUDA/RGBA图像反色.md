# RGBA 图像原地反色

对紧密排列的 8 位 RGBA 图像，每个 CUDA 线程处理一个像素。目标是反转红、绿、蓝三个颜色分量，并保留透明度 A。

## 从像素编号找到颜色分量

每个像素占 4 个字节。线程 `gid` 对应的像素从 `image[4 * gid]` 开始，偏移 `0`、`1`、`2`、`3` 分别对应 R、G、B、A。寻址时乘 **4**，循环只处理前 **3** 个分量。

```cpp
// pixel_count 是像素总数 width * height，image 指向 GPU 上的 RGBA 数据。
size_t gid = static_cast<size_t>(blockIdx.x) * blockDim.x + threadIdx.x;
if (gid < pixel_count) {
    size_t base = 4 * gid;
    for (int channel = 0; channel < 3; ++channel) {
        image[base + channel] = 255 - image[base + channel];
    }
}
```

`gid < pixel_count` 按像素检查边界，最后一个 block 中多出的线程会跳过读写。对于 `unsigned char` 分量 `x`，`x = 255 - x` 用原值计算，结果仍在 `0` 到 `255` 之间，可以直接写回。`x -= 255` 的减法顺序相反。

## 用一个像素检验透明度

手算一个不透明的红色像素 `(255, 0, 0, 255)`。一次反色应得到 `(0, 255, 255, 255)`。若循环写成 `channel < 4`，最后一个分量会变成 `0`，整像素就完全透明了。反色两次又会恢复原值，因此测试应检查调用一次后的四个字节。

相关笔记：[CUDA 执行模型与设备属性](执行模型与设备属性.md)
