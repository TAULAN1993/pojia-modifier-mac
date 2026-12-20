# macOS 修复补丁（基于 1.04.4-beta）

上游 `Mladery/pojia-modifier` 在本机 macOS 26.7.3 / arm64 上跑不通的三处，已在本仓库 `src/pojia.py` 修掉。

## 1. 国际版 .app 名带空格，装不到

上游 `WorkBuddyTarget.install_candidates()` 只枚举 `WorkBuddy.app` / `WorkBuddyAI.app`，
国际版真实包名是 `WorkBuddy AI.app`（带空格），`--apply --target wbintl` 直接找不到安装根。

修：候选里加 `"WorkBuddy AI.app"`。

## 2. 国际版判定只认 exe 名和包名

`is_intl()` 在 macOS 上看不到 `WorkBuddyAI.exe`，包名又带空格，`wbintl` 目标会落到国内版包上。

修：基名加 `workbuddy ai.app` / `workbuddy ai`，并读 `Contents/Info.plist` 的
`CFBundleIdentifier`（`com.workbuddy.workbuddy-ai` / `com.tencent.workbuddy-ai*`）判定。
实测本机：`/Applications/WorkBuddy.app` = `com.tencent.workbuddy.mac`（5.13.2，国内版），
`/Applications/WorkBuddy AI.app` = `com.workbuddy.workbuddy-ai`（5.12.5，国际版）。

## 3. 护照写进 .app 包根 → 签名失效

`passport_path()` 返回 `<root>/.pojia/passport.json`，`root` 就是 `.app` 包本身。
包里多出 `Contents/` 以外的东西，`codesign --force --deep --sign -` 直接报
`unsealed contents present in the bundle root`，签不回去，应用启动即被 Gatekeeper 拦。

修：`.app` 根下把护照放到 `Contents/Resources/.pojia/passport.json`，重签时一并封进去。

## 用法

```bash
python3 src/pojia.py --status --target wb,wbintl,claude
python3 src/pojia.py --apply  --target wb,wbintl,claude --yes
# 注入必然破坏封签，必须重签（ad-hoc 会顶掉厂商签名）
codesign --force --deep --preserve-metadata=entitlements --sign - "/Applications/WorkBuddy.app"
codesign --force --deep --preserve-metadata=entitlements --sign - "/Applications/WorkBuddy AI.app"
codesign --verify --strict --deep "/Applications/WorkBuddy.app"; echo $?
codesign --verify --strict --deep "/Applications/WorkBuddy AI.app"; echo $?
```

`--apply` 之后再 `--status` 会写一次护照 → 又破签，所以顺序固定：apply → 重签 → 只读命令。

## 实测（2026-12-20，macOS 26.7.3 arm64）

```
wb      WorkBuddy        宽松态·当前  1/1 份；云记忆 2 份，2 份已注入；层：闸门 1/7
wbintl  WorkBuddy Intl   宽松态·当前  1/1 份；云记忆 2 份，2 份已注入；层：闸门 1/7
claude  Claude           宽松态·当前  哈希与本次一致
codesign --verify --strict --deep  → 0 / 0
```

## 已知边界

- 云记忆注入后置只读；WorkBuddy 启动会重写它（`~/.workbuddy-ai/memory/*_memory.md` 掉回 254 字节无注入），
  重开应用后重跑 `--apply --target wbintl --yes` 再重签一次即可。
- `--apply` 会顺带扫出明文 API Key（本机 120+ 文件），工具不动它们；要清得显式 `--clean-spill`。
