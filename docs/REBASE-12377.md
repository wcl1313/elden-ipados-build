# iPadOS 27.0.1 (24A446) 移植现状 — elden / TB322FC

日期：2026-12-28　分支：wcl1313/elden-ipados-build（CI）+ jerry-2009/UNIXNU_elden（上游移植仓库）

## 1. 目标 profile（上游 UniXNU 已支持，elden 分支未接线）

`UniXNU/UniXNU: profiles/os/ipados-27.0.1-24A446/profile.toml`

| 项 | 值 |
| --- | --- |
| os name | `ipados-27.0.1-24A446` |
| arch / darwin | `arm64e` / `25.5.0` |
| xnu | `12377.121.6`，revision `ac9718fb1af618d5ce8678d0dc6e8a58f252216f`（Apple 已公开发布该 tag） |
| ios_version | `27.0` |
| 目标机型 | `iPad17,3` / device_class `j820ap` / chip_id 33090 |
| 需要取件 | KernelCache, DeviceTree, StaticTrustCache, Cryptex1,SystemTrustCache |

## 2. 输入件实测（已核对，SHA 匹配 profile）

IPSW：`iPad17,1,iPad17,2,iPad17,3,iPad17,4_27.0.1_24A446_Restore.ipsw`
（2026FallFCS，`11,654,176,243` B，整包 SHA256 `fa93b653cc03c80ee5009302545479cb3b0f7bbaaa43f43a25e70cc328575b7a`）

| 件 | 大小 | SHA256 | 说明 |
| --- | ---: | --- | --- |
| `kernelcache.release.ipad17`（im4p 原始） | 24,014,290 B | `802b495b3c5c587ec7c547c559652a31ebbff05532653441b5df70ee945110e7` | im4p / DER 包装，`krnl`，`KernelManagement_host-514.2.2`，compression=2 (LZSS) |
| 同上 LZSS 解压后 | 80,035,840 B | `38e6d9fa5f789b8228f4617ef4c6d2a3fd8ab564abdc9b62920f1db53fc1780a` | **与 profile 的 `kernel.prelink.kernelcache_sha256` 完全一致** |
| `Firmware/all_flash/DeviceTree.j820ap.im4p` | 65,439 B | 待取 | 27 的 DeviceTree 在 `Firmware/all_flash/`，不在包根（与 17 的排布不同） |
| `043-68950-668.dmg.aea` | 8,254,390,272 B | 待取 | 根文件系统盘，**AEA 加密**；对应 `Firmware/043-68950-668.dmg.aea.trustcache`（85,177 B） |
| `043-69915-784.dmg` | 243,269,659 B | 待取 | Cryptex1（未加密） |
| `043-69093-778.dmg` | 245,366,811 B | 待取 | 未加密 dmg |

取件方式已验证：用 HTTP Range + zip64 远程读取，只拉 `kernelcache.release.ipad17`（约 24 MB / 15 秒），再用 `pyimg4` 解 im4p+LZSS。无需下载 11.6 GB 整包。

## 3. XNU 移植补丁 rebase 实测（关键工作量的量化）

- 上游 elden 锁定的 XNU：`d8b80295118ef25ac3a784134bcf95cd8e88109f`（xnu-10063.141.1，iPadOS 17 系）。
- 目标 XNU：`ac9718fb1af618d5ce8678d0dc6e8a58f252216f`（xnu-12377.121.6，iPadOS 27）。
- 移植补丁 `profiles/v91/reconstruction/xnu-working-tree.patch`：**4,808 行 / 184,292 B / 触及 74 个文件**。
- 在 xnu-12377 工作树上 `git apply --reject` 结果：**51 个文件干净应用，23 个文件有 reject**（多数仅 1 个 hunk）。

冲突文件清单（23）：

```
bsd/kern/kern_exec.c                     bsd/kern/kern_memorystatus_freeze.c
bsd/kern/mach_loader.c                   bsd/kern/ubc_subr.c
bsd/miscfs/bindfs/bind_vfsops.c          bsd/sys/ubc_internal.h
makedefs/MakeInc.def                     osfmk/arm64/caches_asm.s
osfmk/arm64/sleh.c                       osfmk/arm64/start.s
osfmk/arm/arm_init.c                     osfmk/arm/pmap/pmap.c
osfmk/arm/pmap/pmap.h                    osfmk/conf/files.arm64
osfmk/kern/kalloc.c                      osfmk/kern/printf.c
osfmk/kern/sched_clutch.c                osfmk/kern/startup.c
osfmk/kern/zalloc.c                      osfmk/vm/vm_fault.c
osfmk/vm/vm_shared_region.c              osfmk/vm/vm_user.c
pexpert/pexpert/arm64/board_config.h
```

## 4. 换成 27 必须改的地方（清单）

| 位置 | 现值（17 时代） | 27 目标值 |
| --- | --- | --- |
| `board.toml:9` / `porting.toml:7` | `ipados-17.7.11-21H461` | `ipados-27.0.1-24A446` |
| `profiles/v91/image-build/plan.json` → `prelink.original_kernelcache_sha256` | `f18b4df865405f2a287b84977d7aca745e056d656d9fc9df1662970ce2969de7` | `38e6d9fa5f789b8228f4617ef4c6d2a3fd8ab564abdc9b62920f1db53fc1780a` |
| 同上 → `prelink.original_executable_sha256`（30 个 Apple 组件） | 21H461 的 30 个哈希 | 按 24A446 重算（XnuPrelink 已带 `fixtures/fileset-24A446-symbols.json`） |
| `tools/clean_input_check.py` | `original_agent` = `iconservicesagent` `dd01b74e…`（21H461） | 27 版 agent 重算 |
| `tools/reconstruct_v91.py` 的 `XNU` 常量 | `d8b80295…` | `ac9718fb…` |
| `profiles/v91/manifest.json` / `reconstruction/xnu-working-tree.patch` | 对 10063 生成 | 对 12377 重新 rebase 后整仓重签 |

## 5. 下一步执行顺序

1. 修完 23 个 reject hunk（先做 `ubc_subr.c`、`kern_exec.c`、`mach_loader.c`、`pmap.c`、`startup.c` 这批硬依赖）→ 产出可用的 `xnu-working-tree-12377.patch`。
2. 用 `XnuPrelink`（`emit_prelink.py` + `fixtures/fileset-24A446-symbols.json`）对 `38e6d9fa…` 这份 kernelcache 重算 prelink 基线，填回 plan.json。
3. 从 `043-68950-668.dmg.aea`（AEA，配 trustcache `Firmware/043-68950-668.dmg.aea.trustcache`）解出根文件系统，取 27 版 `/usr/libexec/iconservicesagent`。
4. 改 `board.toml` / `plan.json` / `clean_input_check.py` 的哈希与 profile。
5. CI 跑 `tools/build_clean.py --target kernel --variant gui`（不需要 AVB 签名材料），先让 XNU 12377 + elden 驱动编过。
6. kernel 过后再做 `--target boot`（stock_boot / parent_vbmeta / 自备测试密钥 / 84 MiB ELDENRAM / AVB floor 1738713600@footer0），最后走 9008 只写 `boot_a`，不动 BL。

## 6. Rebase 结果（第 2 轮，已产出可套补丁）

产物：`patches/xnu-12377/elden-working-tree.patch`
规模：**71 个文件，+2896 / −91，189,218 B**；在干净的 xnu-12377.121.6 树上 `git apply` 通过，零冲突标记、零 .rej。

关键发现：**Apple 在 10063 → 12377 之间删掉了 BCM2837 板级支持**。
- `config/MASTER.arm64.bcm2837`：12377 里不存在（只有 MASTER.arm64 / .iPhoneOS / .MacOSX / .WatchOS / .BridgeOS）
- `pexpert/pexpert/arm64/BCM2837.h`：12377 里不存在（只剩 H13~H17、VMAPPLE 等）

而 24A446 的 prelink 构建路径仍写着 `DEVELOPMENT_ARM64_BCM2837`，说明上游 UniXNU 自己也是把这套板级文件随补丁带回来的。处理方式：从 xnu-10063（`d8b80295…`）取回这两个文件，再套上原补丁对它们的改动（两文件共 2,594 B 的 hunk，套用干净）。

其余收敛情况：
- 3 个文件的 hunk 在 12377 上自然失效（属上游已修）：`kern_memorystatus_freeze.c`（`#if (XNU_TARGET_OS_IOS && || …` 语法错误上游已修）、`pexpert/…/board_config.h`（MAX_CPUS 8 / MAX_CPU_CLUSTERS 2 上游已是此值）、`osfmk/vm/vm_user.c`（多余的 `(void) indices;` 上游已删）。
- 6 处按 12377 新写法手工重写：`mach_loader.c`、`vm_shared_region.c`（12377 把 `vm_map_set_page_shift()` 改成 `vm_map_pageshift` 变量，4K 分支按新写法落）、`printf.c`（12377 的 `PE_kputc` 判空 + sptm 分支，补 `!= console_write_unbuffered` 与换行时 drain）、`makedefs/MakeInc.def`（`INCFLAGS_SDK` 加 `$(KERNEL_SDKROOT)/usr/local/include`，保留 12377 新增的 iBoot/AppleFeatures 路径）、`osfmk/conf/files.arm64`（AMCC 4 行加 `apple_amcc` 门控）。
- 待编译阶段确认的 3 处：`pmap.c` 的 `uat_bootstrap()` 与 `osfmk/arm64/ppl/` 目录在 12377 已整体移除（PPL/UAT 走新实现），原 hunk 作废；`osfmk/arm64/start.s` 的 BCM2837 计时器路由段被重写，原 hunk 作废；`osfmk/kern/startup.c` 的 `#ifndef BCM2837` 已不存在（trust cache init 现为无条件）。若 elden 配置 `XNU_MONITOR=0`，这三处应无影响，但需实测。
