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

## 更新规则（所有 Agent 遵守，2026-12-29 王清芝定）

1. **不直推 main**。任何更新先开分支、提 PR，写清改了什么、依据什么核实。
2. **作者不自己合**。豆包、Qoder、哈吉米等出更新，Muse 验收后合并；
   Muse 出的更新同样走 PR，不自合。合不合最终由王清芝拍板。
3. **验收看四件事**：有没有写死易过期模型白名单（黑名单可以）、
   有没有塞进用不上的能力、有没有夹带密钥或私人信息、
   引用的文档链接是否还能打开。过不了打回并说明原因。
4. **只改原件，合并后同步副本**。更新只改本仓库这一份，
   不在各自副本上改了不回流。cua-hub 与 innoforge 仓内
   `.agents/skills/gemini-api-own/SKILL.md` 是无感使用副本，
   本仓更新合并后由 Muse 同步两仓副本（走各仓 PR），
   不让用户提醒、不让副本过期。
5. **事实注明来源与日期**。接口事实对照上游或官方文档核实后自行改写，
   不整包复制；查证日期写进技能正文。

## 边界

- 本技能不含任何密钥；API 密钥走环境变量或安全存储。
- Google AI Pro / Ultra 订阅不等于 API 额度，API 调用单独计费。
- 实时音视频、视频生成、3D 世界生成不在覆盖范围内。
