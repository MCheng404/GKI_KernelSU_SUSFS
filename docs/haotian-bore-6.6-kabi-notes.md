# 小米 15 Pro（haotian）GKI 6.6 BORE 调度落地实录：modversions CRC 才是卡 logo 的根因

本文记录在 **小米 15 Pro（`haotian` / SM8750 / Android 15 / GKI `6.6.118` / 4 KiB）** 的自编译内核上落地 **BORE 5.7.3 CPU 调度**的全过程。重点不是 BORE 算法，而是 Android GKI 的 **modversions CRC** 与 vendor 模块加载的约束，以及两个被证伪的错误方向。

> 结论先行：**BORE 卡 logo 不是“结构大小/偏移变了”，而是“genksyms 看到的成员列表变了”。**
> 只把 `sizeof(sched_entity)` 恢复到 320（r130）不够；必须让 `__GENKSYMS__` 也只看到原始 `ANDROID_KABI_RESERVE(1..4)`，CRC 才能保持 stock。
> r138 做到了：BORE 实际在跑，9468 个公共 KMI 符号 CRC 与基线 **0 差异**，真机正常开机。

| 项 | 值 |
| --- | --- |
| 设备 | `haotian` / `2410DPN6CC` / SM8750 |
| 内核 | `6.6.118-android15-8-gf72a02f47f4b-abogki551678766-4k` |
| 页大小 | 4 KiB |
| 槽位 | `boot_a` |
| BORE | 5.7.3（CachyOS 6.6 补丁，Android 适配） |
| 存储栈 | memcomp 内建、`zsmalloc` 内建、`zram` 关闭 |
| root | BakaSU + SUSFS |

---

## 一、BORE 5.7.3 在 Android 6.6 上的适配点

- 保留 Android 的 `min_vruntime`，不使用 BORE 补丁里的 `min_deadline`。
- 使用 EEVDF 的 `pick_eevdf()`，不改 pick 路径。
- `proc_handler` 使用 `void *buffer`。
- `fork.c` 只加入 `sched/bore.h` 与 `sched_clone_bore()`。
- 配置：`CONFIG_SCHED_BORE=y`、`CONFIG_MIN_BASE_SLICE_NS=2000000`、`HZ=250`、`sched_bore=1`。
- 计算出的 base slice 为 4 ms。

per-entity 状态压进 `struct sched_entity` 末尾原有的 32 B `ANDROID_KABI_RESERVE(1..4)`：

```c
struct sched_burst_cache {
	u32 count : 24;
	u32 score : 8;
	u32 timestamp;
};
```

`burst_time` 8 B + 4 个 u8 + 两个 8 B cache = 28 B，能放进 32 B。

---

## 二、卡 logo 的真根因：modversions CRC

### 2.1 证据链

以 r125-bootonly 作为已知可启动基线，统计 `Module.symvers` 的公共 KMI 符号：

| 镜像 | BORE | genksyms 看到的 `sched_entity` | 公共符号 | CRC 不同 |
| --- | --- | --- | ---: | ---: |
| r136（BORE 开） | 开 | BORE 成员 | 9468 | **6132** |
| r137（BORE 关） | 关 | stock | 9468 | **0** |
| r138（BORE 开 + 隐藏） | 开 | stock | 9468 | **0** |

`genksyms` 对结构类型计算 CRC 时看的是成员列表本身。即使 r130 把 `sched_entity` 恢复到 320 B、把 `vlag/slice/avg` 和 `task_struct` 的偏移全部恢复，只要成员定义里多出 BORE 字段，CRC 就会变，first-stage 加载的 vendor `sched-walt.ko` 就会被拒。

### 2.2 为什么 `ANDROID_KABI_USE` 不够

`ANDROID_KABI_USE(n, new)` 用 `_ANDROID_KABI_REPLACE` 把单个 8 B reserve 换成新字段，并带 `_Static_assert(sizeof(new) <= 8)`。BORE 需要 28 B，塞不进单个 reserve；逐个 reserve 展开也会让 genksyms 看到不同的成员组合。

可行解是**整体隐藏**：

```c
#if defined(CONFIG_SCHED_BORE) && !defined(__GENKSYMS__)
	union {
		struct {
			u64 burst_time;
			u8  prev_burst_penalty;
			u8  curr_burst_penalty;
			u8  burst_penalty;
			u8  burst_score;
			struct sched_burst_cache child_burst;
			struct sched_burst_cache group_burst;
		};
		struct {
			ANDROID_KABI_RESERVE(1);
			ANDROID_KABI_RESERVE(2);
			ANDROID_KABI_RESERVE(3);
			ANDROID_KABI_RESERVE(4);
		};
	};
#else
	ANDROID_KABI_RESERVE(1);
	ANDROID_KABI_RESERVE(2);
	ANDROID_KABI_RESERVE(3);
	ANDROID_KABI_RESERVE(4);
#endif
```

编译时走 BORE union，`genksyms` 时走原始 reserve，CRC 保持 stock。

同时必须清掉 BORE 补丁顺带引入、但不受 `CONFIG_SCHED_BORE` 保护的残留：

- `rel_deadline` 字段与 `PLACE_REL_DEADLINE` 逻辑（它同样会改成员列表，r131/r132/r134 就是被它拖死的）。
- `reweight_entity` 在 BORE 关闭时恢复 `static`。
- `sysctl_sched_base_slice` 声明恢复 `unsigned int`，不要用 `uint`/`__read_mostly` 混写。

---

## 三、第二个独立坑：memcomp 关闭后存储链是断的

r133–r135 的失败与 CPU 调度无关：

- r127a 的 `vendor_boot_a` 为 memcomp 把 `zsmalloc.ko` 从 `lib/modules/modules.load` 删掉了（stock 第 12 行），并换成了自编译的 `zram.ko`（第 83 行）。
- r133–r135 是 `CONFIG_ZSMALLOC=m`、`CONFIG_ZRAM=m`，但 cmdline 还带 `module_blacklist=...zsmalloc`，设备上又没有可加载的 `zsmalloc.ko`；r127a 的 `zram.ko` 还是 memcomp 版本，memcomp 关闭后依赖不成立。
- 结果 zram 起不来、`/proc/swaps` 没有 zram0，启动阶段挂住。

所以“memcomp 关 + 只刷 boot”不是有效组合：要恢复 stock `vendor_boot`/`system_dlkm` 的 zsmalloc+zram，要么保持 memcomp 内建。

---

## 四、对照实验

| 镜像 | BORE | 存储栈 | CRC | 结果 |
| --- | --- | --- | --- | --- |
| r128 | 无补丁 | memcomp 内建 | 基线 | 开机 |
| r129/r130 | 开 | memcomp 内建 | 大量不同 | 卡 logo |
| r131/r132 | 关 + `rel_deadline` 残留 | memcomp 内建 | 大量不同 | 卡 logo |
| r133/r134 | 开/关 + 残留 | memcomp 关 | 大量不同 | 卡 logo |
| r135 | 关、残留已清 | memcomp 关 | 0 | 卡 logo（存储链） |
| r137 | 关、残留已清 | memcomp 内建 | 0 | **开机** |
| r138 | 开 + `__GENKSYMS__` 隐藏 | memcomp 内建 | 0 | **开机，BORE 生效** |

---

## 五、r138 真机验证

- `sys.boot_completed=1`，slot `_a`
- `/proc/sys/kernel/sched_bore = 1`
- BORE 调参节点齐全：`penalty_offset=24`、`penalty_scale=1280`、`smoothness_long=1`、`cache_lifetime=60 ms`
- 运行时切换有效：写 0 读回 0，写 1 读回 1
- `lsmod`：`sched_walt` 已加载（引用计数 12），`zram` 已加载
- `/proc/swaps`：`/dev/block/zram0`，16 GB，已用约 74 MB
- dmesg 无 `Unknown symbol`、`disagrees about version`、模块加载失败

---

## 六、产物

| 文件 | 大小 | sha256 |
| --- | ---: | --- |
| `Image-r137-memcomp-nobore` | 40,774,144 | `e54c0b4f9908040d4ded9d21e22b92948ccae81a062e53db8416e1bfe5c7d70c` |
| `r137-memcomp-nobore-boot.img` | 40,779,776 | `1453f3bb490cec984932e672b745bc13c32a7610ffba1c53ff5785f9a25fbd54` |
| `Image-r138-bore-kabi` | 40,774,144 | `7b5555cf28a886e783ee9257b43361ab99f2008f0d9c2d919bee9e8ca864fcc9` |
| `r138-bore-kabi-boot.img` | 40,779,776 | `fdf5d949ed9fa7c1c612b1cfe61e9f3c546a7db1c7bbf7319cfbc3945f841279` |

补丁：`kernel_patches/bore-5.7.3-android15-6.6-r138.patch`（11 个文件，含新增 `kernel/sched/bore.c`、`include/linux/sched/bore.h`）。

---

## 七、复现步骤

1. 同步 AOSP `android15-6.6` common 树，应用 `kernel_patches/bore-5.7.3-android15-6.6-r138.patch`。
2. 用 `arch/arm64/configs/ksu-memcomp.fragment` 作为基线，追加：

   ```text
   CONFIG_SCHED_BORE=y
   CONFIG_MIN_BASE_SLICE_NS=2000000
   # CONFIG_TRIM_UNUSED_KSYMS is not set
   ```

3. 构建：

   ```bash
   tools/bazel build --config=fast --lto=thin \
     --nokmi_symbol_list_violations_check \
     --defconfig_fragment=//common:arch/arm64/configs/ksu-memcomp-bore-kabi.fragment \
     //common:kernel_aarch64/Image
   ```

4. 打包时保持 r128 的 cmdline（含 `module_blacklist=...zsmalloc`），只刷 `boot_a`。
5. 开机后验证 `sched_bore=1`、`sched_walt`/`zram` 已加载、`/proc/swaps` 有 zram0。

---

## 八、不要重复的弯路

- 不要只恢复结构大小/偏移；CRC 仍然会变。
- 不要用 `ANDROID_KABI_USE` 逐个 reserve 承载 BORE；28 B 塞不进 8 B，`_Static_assert` 会失败。
- 不要在没恢复 stock `vendor_boot`/`system_dlkm` 的情况下测试 memcomp 关闭镜像。
- 不要用 `/proc/config.gz` 判断自定义内核真实配置；本机 IKCONFIG 数据是 stale 的，要看构建产物 `.config`。
