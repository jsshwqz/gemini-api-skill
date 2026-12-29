# gemini-api-skill

一份自有的精简 Gemini API 技能，给多个 Agent 共用。
2026-12-29 建：核实谷歌开源 gemini-skills 后，决定不装六个包、
只留自己用得上的，统一成这一份。原则：知识用文字，调用用 Rust；
易变的东西（模型名、SDK 版本）不写死，开工先查官方现行文档。

## 内容

- `skills/gemini-api-own/SKILL.md` — 技能本体，通用技能格式
  （文件头带 name / description）。

## 其他 Agent 怎么用

任选一种：

1. **拉仓库**：`git clone https://github.com/jsshwqz/gemini-api-skill.git`，
   把 `skills/gemini-api-own/` 整个目录放进该 Agent 的技能目录。
2. **直接读文件**：让 Agent 打开本仓库的 `skills/gemini-api-own/SKILL.md`
   通读一遍，照着做。适合不支持技能目录的 Agent。
3. **手动转发**：把 `SKILL.md` 全文贴给 Agent，并说明
   “写 Gemini API 代码时按这份来”。

更新只改本仓库这一份，各 Agent 重新拉取即可，不要各改各的副本。
接口事实参考上游 `google-gemini/gemini-skills`（Apache-2.0 License），自行改写、未整包复制。

## 边界

- 本技能不含任何密钥；API 密钥走环境变量或安全存储。
- Google AI Pro / Ultra 订阅不等于 API 额度，API 调用单独计费。
- 实时音视频、视频生成、3D 世界生成不在覆盖范围内。
