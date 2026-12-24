# J3 数据泄露检查器 · 千界花园（J 系）


> [!NOTE]
> **📌 仓库状态** · 🟢 活跃 · `Python` · 最近推送 2026-12-25 · 提交历史见 [commits](https://github.com/YIMENGLAOSHI/garden-leakcheck/commits/main) · **千界花园 J3 系**
> 🏠 [账户主页](https://github.com/YIMENGLAOSHI) ｜ 🗂 [全目录 garden-index](https://github.com/YIMENGLAOSHI/garden-index) ｜ 📜 [运营登记 garden-registry](https://github.com/YIMENGLAOSHI/garden-registry)

AI 识别主张最常见的自欺是**数据泄露**：train/test 精确或近重复、背景偏差。本工具把泄露检查做成主张准入的前置门：发现泄露 ⇒ 主张在数据层面判未通过，精度本身作废。

**文档**：docs/立项说明书.md、docs/数据纪律.md、docs/复用矩阵.md、templates/、ledger/。**专利**：patents/ 专利判定：可立模板 —— 「训练/评测管线的数据泄露互锁检查装置」：与训练流水线的自动阻断联动属技术特征；智力规则风险由代理人评估

## 仓库档案

| 项 | 值 |
|---|---|
| 一句话定位 | 数据泄露检查器 |
| 所属体系 | 千界花园 J3 系 |
| 主语言 | Python |
| 提交 / 最近推送 | 45 次提交 / 2026-12-10 |
| 当前状态 | 🟢 活跃 |
| 根目录内容 | `LICENSE` `NOTICE.md` `docs/` `ledger/` `patents/` `templates/` `tools/` |

> 本仓公开的是**方法、模板与可核对记录**，不是既成结论。判定与数字以带锚点的 `docs/` / `ledger/` 记录为准；未经外部复核的主张一律默认 **Suspended**，编译或自检通过不等于语义正确。

## 目录说明

| 目录 | 用途 |
|---|---|
| `tools/` | `leakcheck.py`（精确重复 + 5-gram 近重复）与自测夹具 `_train.csv` / `_test.csv` |
| `docs/` | 立项说明书、数据纪律、复用矩阵等治理文档 |
| `templates/` | 预注册模板、阶段门评审表 |
| `ledger/` | 追加式台账：每条判定的五态结论与原始文件哈希，只追加不改写 |
| `patents/` | 专利判定说明（不立/模板/草案） |

## 复现命令

```bash
# 自测（与 CI 一致）
python3 tools/selftest.py

# 对一对 train/test 直接跑（列名按 CSV 表头指定）
python3 tools/leakcheck.py --train tools/_train.csv --test tools/_test.csv --text-col text --id-col id
```

未在本机验证：无。

## 🔗 关联项目

| 项目 | 关系 |
|---|---|
| [garden-gatekeeper](https://github.com/YIMENGLAOSHI/garden-gatekeeper) | 五维验收前置门 |
| [garden-forecast-null](https://github.com/YIMENGLAOSHI/garden-forecast-null) | 预测基线前置门 |

**完整目录**：[garden-index](https://github.com/YIMENGLAOSHI/garden-index)
