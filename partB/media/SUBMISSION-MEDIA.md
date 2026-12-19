# Task 2 提交媒体清单（2B 附件）

以下文件由 bench.py / prep_clips.py 生成，用于 2B 提交中"original/marked/
transformed example clips and a playable marked full KOS PV"一项。
如提交系统有大小限制，完整标记 PV 单独提供链接并在报告中注明 SHA-256。

## 基准注册（含每段 SHA-256、采集历史、预处理步骤）

- `task2/work/clips.json` — 10 段基准的完整登记（哈希、起止时间、fps、尺寸、来源类、采集/预处理记录）

## 原始基线（未标记，与标记版同工作设置配对，供教师对比播放）

- `task2/work/baseline/pv1..pv5.mp4` — KOS PV 节选（AI），5 段 × 5s
- `task2/work/baseline/cam1..cam5.mp4` — 手机自拍（CAMERA），5 段 × 4.5–7s

## 标记版（可播放、含音轨）

- `task2/work/marked/{id}_marked.mp4` — 10 段标记基准
- `task2/work/marked/KOS-PV-full_marked.mp4` — **完整 KOS PV 标记版**（1080p，34.1s，35/35 段可验证）
- `task2/work/marked/KOS-PV-full_verify.json` — 其独立验证输出

## 变换样例（每族每段一个，G3 证据）

- `task2/work/transformed/{id}_{reencode|resize75|halffps|crop95}.mp4` — 40 个

## 攻击样例（G2 证据，均可由 attacks.py 复现）

- `task2/work/attacks/{id}_labelflip.mp4` — 10 个标签改写
- `task2/work/attacks/{id}_selfsign.mp4` — 10 个未授权自签
- `task2/work/attacks/{id}_transplant.mp4` — 10 个证据移植（全部跨 AI/CAMERA 类，半数含区间偏移）

## 视觉审查素材（G4）

- `task2/work/review/cmp_f60.png`、`cmp_f110.png` — 未标记/标记同帧并排
- `task2/work/review/heat_f60.png`、`heat_f110.png` — 10× 放大差分热图

## 实验记录

- `results.csv`（仓库根目录）— 90 行实验数据（10 段 × E1–E6）
