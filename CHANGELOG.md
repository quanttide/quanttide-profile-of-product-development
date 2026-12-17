# CHANGELOG

所有显著变更记录在此文件。格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.0.0/)，条目只记用户可感知的档案变化，同一批工作合并成一条。

## [Unreleased]

### Added

- Add `qtcloud-org/prototypes/studio.html`：组织云 Studio 原型原始文件（CEO 办公室 2026-12-17 版，五页：总览 / 组织间汇报 / 组织内汇报 / 成员台账 / 职位监测）
- Add `qttech/prototype.png`：量潮科技产品原型图（数据、课堂、云、咨询四类产品一图）
- Add `AGENTS.md` 叙事逻辑一节与 `CONTRIBUTING.md`：档案只陈述事实（谁是什么、谁给谁、在哪一层），由事实推出的规范不写进档案；给出判据（能被指认才算事实）、自检清单与三层提交路径
- Add 产品架构正本（`index.md`）：门店与中央厨房（四个业务平台 ← 一系列云）、餐厅与厨房（lite ← studio）两对关系分属两层；档案类型与读法仍留在 README
- Add `myst.yml`：本仓可按 MyST 站点成书，toc 为产品架构正本、README、CHANGELOG，产品目录随 `folders` 自动展开
- Add 评估档案五份（源：2026-12-10 CEO 办公室实测）：qtdata、qtclass、qtcloud、qtcloud-data 补 `evaluation.md`，按业务目标拆评估维度，每个维度给评估问题与验证方法，实测结果标日期回填
- Add qtconsult profile（index.md + evaluation.md）：货架上第四件（数据、课堂、云、咨询），上架内部解决方案，侧重能用；首轮实测卡在入口与表单位置
- Add qtconsult/requirement.md（用户故事地图）：画像为需要方案直接能用的企业用户；P0 是分层分得清、lite 方案能照着做完、企业信息表单在 studio，P1 是 AI 只读页面就能执行
- Add qtclass/backlog.md（迭代计划）：对比产品原型 V2.0 与线上版逐屏差距，按「卡在身份 / 卡在支付 / 现在能做」分三类；暂不做账号与支付，只排五个无人依赖的阶段，命名沿用站内「实践」「我的」，不改回原型的「任务」「个人」；等身份云与支付云的条目单独列出不定时间
- Add qtfounder profile（index.md：qtfounder src/cli 产品报告，AI 辅助创始人的个人把关系统）
- Add 档案缺口 section（产品档案待建：qtcloud-connect、qtcloud-human、qtcloud-work）
- Append 演化路径 section to qtcloud/index.md（实验台 qtfounder → 模块化 qtcloud-* → 主站 qtcloud 三层演化）
- Add evaluation.md as standard archive type（评估档案：业务目标验证）；为 qtrecurit、qtcloud-human 同步 evaluation.md（源：quanttide-human 实验室业务评估）
- Add product profile for qtcrowd（量潮众包），based on quanttide-tech intention/journal
- Register qtconsult in README 前台产品列表

### Changed

- Replace `qtconsult/requirement.md`：旧稿（用户故事地图）换成《量潮咨询 · 产品需求文档 V0.1》原文——以课堂 V0.4 为蓝本改写的咨询侧 MVP，四端分工、八个功能模块 Q-01~Q-36、八阶段实施、数据模型与验收标准；旧稿当次删除，不留两处事实源；入仓前脱敏，文中人名换为角色称谓（CEO / 公司议长 / CEO 办公室），内容不变
- Simplify `index.md`：删去配方在四个位置的流转、五条约束、客户与验收、量潮云兼两职的交代，以及「两对关系不能压成一层」的元论证；标题改为「A vs B」，正文句子逐字保留，只删节与调序
- Update qtclass 原型页到 V2.0（CEO 办公室 2026-12-07 版）：从四页扩到八页——任务大厅、课堂、课程、课程详情与报名、作品、管理（导师视角）、个人、全局约定；每页加 `p1`–`p8` 锚点供小程序按页跳转；已脱敏（去署名）
- Rename qtclass 原型页 `lite.html` → `prototype-lite.html`；页内标题、封面、页脚统一为「量潮课堂 Lite · 产品原型 V2.0」，打开就知道这是产品原型
- Move 产品体系档案索引 from index.md to README.md；index.md 先重写为产品体系简介，本轮再改写为产品架构正本
- Rewrite index.md：从对外业务说明改为产品体系档案索引（档案类型 + 前台/后台/内部工具清单 + 档案缺口 + 维护约定），补齐 32 个产品的登记（原缺 qtcloud-work、qtcloud-human、qtfounder）
- Upgrade index.md：从技术档案索引升级为业务说明文档，面向普通用户

### Removed

- Remove portal.md（原 index.md 的对外业务说明：定价/SLA/FAQ/联系方式）

## [0.1.1] - 2026-06-28

### Added

- Add contract.md and blueprint.md for qtcloud-devops

### Changed

- Update qtcloud-devops profile for cli/v0.6.1

## [0.1.0] - 2026-06-28

### Added

- Add AGENTS.md
- Add contract.md for qtcloud-product and qtadmin
- Add user/business perspective to blueprint
- Add blueprint.md for qtcloud-product and qtadmin
- Add product profile dirs for qtcloud-product and qtadmin

### Changed

- Rewrite contract.md as user-facing docs
- Rename to 业务视角, adjust content
- Update README title

### Removed

- Clear repo, keep only README
