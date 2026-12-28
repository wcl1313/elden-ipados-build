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
