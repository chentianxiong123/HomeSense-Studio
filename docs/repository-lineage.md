# HomeSense 仓库血缘与时间考究表

本文件记录 HomeSense 系列仓库的创建顺序、当前状态，以及各仓库与总归档仓库 `HomeSense-Studio` 的父子/子集关系。

## 总仓库（父集）

`chentianxiong123/HomeSense-Studio` 是这一族的**父集 / 总归档仓库**。它自身是 main 分支上的 v3 归档形态，同时把早期仓库以分支和 tag 的形式收进来：

- `source/HomeSense`
- `source/HomeSense-Studio-v1`
- `source/HomeSense-Studio-v6`
- `source/adb-cli`
- `source/hami-cli`
- `source/mi-cli`
- `source/HomeCast`
- tag `v1.0-*`、`v2.0-*`、`v6.0-newapi`

因此 `HomeSense-Studio` 本身不是它自己的子集；它是父集。

## 创建顺序 / 状态表

| 顺序 | 仓库 | created | 状态 |
|---|---|---|---|
| 1 | HomeSense | 2026-04-07 06:31 | archived |
| 2 | adb-cli | 2026-04-11 08:05 | archived |
| 3 | hami-cli | 2026-04-11 08:07 | archived |
| 4 | mi-cli | 2026-05-18 13:59 | archived |
| 5 | HomeSense-Studio-old | 2026-05-19 10:21 | active |
| 6 | HomeSense-Studio | 2026-06-07 02:23 | active（父集/总归档） |
| 7 | HomeSense-Studio-v6 | 2026-09-04 02:42 | archived（2026-11-28 删除独立仓库，内容保留在本仓库 `source/HomeSense-Studio-v6`） |

## 子集关系核对

通过 GitHub API 对比 git object，以下子仓库内容已经完整存在于父仓库中：

| 子仓库 / ref | 父仓库 ref | 结果 |
|---|---|---|
| `HomeSense` `main` | `HomeSense-Studio` `source/HomeSense` | tree SHA 相同 |
| `HomeSense-Studio-old` `master` | `HomeSense-Studio` `source/HomeSense-Studio-v1` | commit SHA 相同 |
| `HomeSense-Studio-v6` `main` | `HomeSense-Studio` `source/HomeSense-Studio-v6` | tree SHA 相同 |
| `mi-cli` `master` | `HomeSense-Studio` `source/mi-cli` | commit SHA 相同 |
| `adb-cli` `main` | `HomeSense-Studio` `source/adb-cli` | commit SHA 相同 |
| `hami-cli` `main` | `HomeSense-Studio` `source/hami-cli` | commit SHA 相同 |

结论：

- `HomeSense-Studio-old` 是父集 `HomeSense-Studio` 的子集；虽然它仍是 active 独立仓库，但内容已经在父仓库中。
- `HomeSense-Studio-v6` 独立仓库已删除（2026-11-28），但内容以 `source/HomeSense-Studio-v6` 分支完整保留。
- `HomeSense-Studio` 是父集，不是子集。

## 备份

被删除的 `HomeSense-Studio-v6` 完整 mirror 备份：

```text
/mnt/shared/_deleted-repos-backup/HomeSense-Studio-v6.git
```

包含：

```text
refs/heads/main       98cef18b76186e0b97fe932207331f46520392d5
refs/tags/v6.0-newapi 81acbaf3376cfd006d66335cf3e856dd0baf2466
```
