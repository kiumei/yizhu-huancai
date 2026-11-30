# 第一阶段模型归档包

为满足 GitHub 单文件 `100 MiB` 限制（同时避免大体积 `.ply` / `.splat` 直接以裸文件追踪），本目录将第一阶段模型按用途打包为两个 `.zip` 归档文件。

## 归档清单

| 压缩包 | 大小 | 压缩方式 | SHA-256 | 包含模型 |
| --- | --- | --- | --- | --- |
| `stage1_web_splats.zip` | `24.16 MiB` (`25,333,650` 字节) | `ZIP_DEFLATED` | `0e37ea135969ed3d369580d0f8607d5f4dc6e9557030b51de66af795ae24e2bf` | `capture01_v1_3dgs/model_10000.splat`、`stylization/example-broche-rose-gold.splat`、`stylization/vangogh_broche.splat`、`env_check_south_building_3dgs/model_2000.ply`、`env_check_south_building_3dgs/model_2000.splat` |
| `stage1_capture01_ply.zip` | `86.72 MiB` (`90,931,182` 字节) | `ZIP_LZMA` | `a7fb5f2fc0495a2b2fe29193b536fbbcc7f351fffba3701f1beb9ae2cddb2e25` | `capture01_v1_3dgs/model_10000.ply`（464,680 点标准 3 阶球谐 3DGS PLY） |

> 注：`stage1_capture01_ply.zip` 采用 `ZIP_LZMA` 以确保稳妥小于 `100 MiB`，请使用下方 Python 命令、7-Zip、Bandizip 或新版 WinRAR 解压（部分旧系统自带解压工具不支持 LZMA）。

## 解压到本地工作目录

在仓库根目录执行（会自动解压到 `outputs/` 并复制网页测试模型到 `web/public/models/`）：

```powershell
.\.venv\Scripts\python.exe -m zipfile -e models/stage1_web_splats.zip outputs/
.\.venv\Scripts\python.exe -m zipfile -e models/stage1_capture01_ply.zip outputs/reconstruction/

Copy-Item outputs/reconstruction/capture01_v1_3dgs/model_10000.splat web/public/models/capture01_v1.splat -Force
Copy-Item outputs/stylization/example-broche-rose-gold.splat web/public/models/example-broche-rose-gold.splat -Force
Copy-Item outputs/stylization/vangogh_broche.splat web/public/models/vangogh_broche.splat -Force
```
