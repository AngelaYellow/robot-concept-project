# 机器人概念设计协作仓库

四人使用 Blender 5.0.0 分别制作上肢、下肢、收纳装置和场景。主干 `main` 保存可用于总装的阶段成果，成员在个人分支开发和备份，通过 Pull Request（PR）交付。

## 一、分工与工程文件

| 模块 | 负责人 | 个人分支 | 专属目录与主文件 | 导出集合 |
| --- | --- | --- | --- | --- |
| 上肢 | 待认领 | `dev/upper-limb` | `03_assets/upper_limb/upper_limb.blend` | `COL_UpperLimb` |
| 下肢 | 待认领 | `dev/lower-limb` | `03_assets/lower_limb/lower_limb.blend` | `COL_LowerLimb` |
| 收纳装置 | 待认领 | `dev/storage-unit` | `03_assets/storage_unit/storage_unit.blend` | `COL_StorageUnit` |
| 场景 | 待认领 | `dev/environment` | `03_assets/environment/environment.blend` | `COL_Environment` |

开工前，全组在 [工程规范](01_docs/SPEC.md) 确认接口坐标、尺寸和 Blender 设置。每条个人分支按表由对应负责人推送。

| 共享位置 | 用途 |
| --- | --- |
| [下肢外骨骼穿戴演示动画和尺寸计算器](01_docs/gb_t_10000.html) | 克隆或下载后，用浏览器打开 HTML。可播放从站立、坐姿贴腿到折叠收纳的动画，调整身高和髋膝角度，查看折叠高度、前后进深和电机离底托间隙。 |
| [汇报大纲](01_docs/ppt_outline.md) 与 [镜头交接记录](01_docs/handoff_log.md) | 讲稿、分镜和首尾帧位姿登记 |
| `02_ik_data/scripts/` 与 `02_ik_data/trajectories/` | 逆解算脚本、轨迹和镜头衔接数据 |
| `03_assets/textures/` | 各模块的外部贴图 |
| `04_assembly_and_anim/` | 白模就绪后，创建 `master_assembly.blend` 并用相对路径 Link 四个集合。独立镜头存入 `anim_shots/` |

## 二、首次上手

安装 Git 与 Blender 5.0.0，选一个全英文且无空格的本地目录。把下面两句话依次发给终端 AI。

> 帮我克隆 `https://github.com/AngelaYellow/robot-concept-project.git`。进入仓库后先阅读 `AGENTS.md`。

> 我负责［上肢／下肢／收纳／场景］。请根据分工表，切换到跟踪同名远程分支的个人开发分支，告诉我当前分支名和我负责的目录。

四个远程分支已经建好。本地首次使用可运行 `git switch --track origin/dev/upper-limb`（以上肢为例），以后用 `git switch dev/upper-limb`。初次建库提供文档和空目录，模块负责人在接口确认后创建表中对应的 Blender 文件。

## 三、日常协作

**同步队友成果**时，把 `origin/main` 合并进自己的 `dev/...`。**交付阶段成果**时，从自己的 `dev/...` 向 `main` 提 PR。平时备份只推个人分支。改 PPT 大纲、脚本、轨迹或模型都遵循同一流程。

| 日常任务 | 可以直接发给终端 AI 的话 |
| --- | --- |
| 开工前同步 | 我已保存并关闭 Blender。请核对我的个人分支和工作区，干净时执行 `git fetch origin`，再把 `origin/main` 合并进来，列出更新的模块。若有未提交文件，先让我选提交或暂存。 |
| 做到一半，备份 | 我改了［自己的目录／共享文件］，本次进度是［说明］。请检查大小和范围，只提交这些路径，推送到我的个人分支。 |
| 做完一个阶段，交付 | 我已关闭 Blender。请检查［目录和改动说明］，提交到我的分支，合并最新主干，核对整个 PR 的变更清单，推送并创建目标为 `main` 的 PR，给我链接。 |
| 看总装效果 | 帮我在个人分支同步主干。总装文件提交后，用 Blender 打开 `04_assembly_and_anim/master_assembly.blend` 查看，查看结束后关闭即可。 |

提交模型前，按 [工程规范](01_docs/SPEC.md) 应用缩放、清理未用数据、保存并关闭 Blender。每个模块可在其目录放一张约 100–300 KB 的 `preview.jpg`。

打开 PR 的 **Files changed**，逐项核对自己的模块和这次负责的共享文件。有队友的模型改动时先核实归属。检查通过后选择 **Create a merge commit**。合并完成后保留个人分支，下一阶段继续使用。遇到二进制冲突，请把路径发给两位相关负责人共同确认。
