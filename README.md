# Wanaka 玩家猫聊天表情包 · 统一交付总目录

- **总计**：**33 枚行内 Emoji** + **29 套透明动态大表情 (WebP)** + **29 张静态封面 (PNG)** + **29 套透明 GIF** + **29 套透明 PNG 序列** + **29 条定稿 720p 原片 MP4**
- **技术合规**：100% 满足 [Issue #14061](https://github.com/Wanaka-studio/wanaka-platform/issues/14061) 全部规范（全无文字、深浅聊天气泡均可辨识、80% 安全区、480px WebP ≤ 500KB、240px 封面 ≤ 80KB、128px 行内 ≤ 40KB）

## 目录结构
- `index.html` — **零依赖独立展示与聊天室实测站点**（双击即可本地打开，或整包上传 GitHub Pages / Cloudflare Pages / Netlify / 内网静态服务器直接上线）
- `01_inline_emoji_128px/` — 33 枚行内 Emoji（128×128 透明 PNG，≤40 KB）
- `02_animated_webp_480px/` — 29 套动态大表情（480×480 透明动态 WebP，24 fps，1–2 s，≤500 KB，单次播放）
- `03_posters_240px/` — 29 张静态封面（240×240 透明 PNG，≤80 KB）
- `04_transparent_gif/` — 29 套透明抠图 GIF（Mac 访达按空格即可直接动态预览）
- `05_png_sequences/` — 29 套透明 PNG 逐帧序列文件夹
- `06_original_mp4_720p/` — 29 条定稿 720p 绿幕原片视频（不含淘汰废片）
- `07_client_integration_sample/` — 客户端首批联调样例包
- `08_qa_preview_boards/` — 全家福总览图（`00_all_33_overview_board.png`）与各批次验收看板
- `manifest.json` / `manifest.csv` — 全量 33 项元数据与相对路径清单

## 全量 33 项清单
| # | ID | 中文名 | 英文名 | 类型 | WebP 体积 | 封面 | 行内 |
| :---: | :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| 1 | `wanaka_laugh` | 大笑 | Laugh | 动态 + 行内 | 497.2 KB | 45.8 KB | 18.1 KB |
| 2 | `wanaka_clap` | 鼓掌 | Clap | 动态 + 行内 | 491.3 KB | 36.8 KB | 19.7 KB |
| 3 | `wanaka_shock` | 震惊 | Shock | 动态 + 行内 | 485.4 KB | 32.7 KB | 17.2 KB |
| 4 | `wanaka_heartbreak` | 心碎 | Heartbreak | 动态 + 行内 | 482.4 KB | 43.9 KB | 15.1 KB |
| 5 | `wanaka_speechless` | 无语 | Speechless | 动态 + 行内 | 497.5 KB | 33.1 KB | 17.6 KB |
| 6 | `wanaka_celebrate` | 庆祝 | Celebrate | 动态 + 行内 | 490.0 KB | 42.5 KB | 20.2 KB |
| 7 | `wanaka_gg` | GG | GG | 动态 + 行内 | 486.3 KB | 43.4 KB | 18.6 KB |
| 8 | `wanaka_rematch` | 再来一局 | Rematch | 动态 + 行内 | 493.8 KB | 46.6 KB | 20.9 KB |
| 9 | `wanaka_hi` | 打招呼 | Hi | 行内静态 | - | - | 18.4 KB |
| 10 | `wanaka_run` | 冲刺 | Rush | 行内静态 | - | - | 15.8 KB |
| 11 | `wanaka_hey` | 登场 | Hey | 行内静态 | - | - | 20.0 KB |
| 12 | `wanaka_stare` | 淡定盯 | Stare | 行内静态 | - | - | 20.1 KB |
| 13 | `wanaka_gaming` | 搓手柄 | Lock In | 动态 + 行内 | 478.2 KB | 40.9 KB | 19.5 KB |
| 14 | `wanaka_rage` | 红温炸毛 | Gamer Rage | 动态 + 行内 | 490.2 KB | 32.5 KB | 17.8 KB |
| 15 | `wanaka_carry` | 带飞MVP | MVP Carry | 动态 + 行内 | 491.8 KB | 41.9 KB | 17.0 KB |
| 16 | `wanaka_question` | 黑人问号 | Huh? | 动态 + 行内 | 493.2 KB | 44.2 KB | 17.7 KB |
| 17 | `wanaka_afk` | 挂机摸鱼 | AFK | 动态 + 行内 | 492.3 KB | 38.5 KB | 19.3 KB |
| 18 | `wanaka_pls` | 求带飞 | Pls Carry | 动态 + 行内 | 492.1 KB | 43.5 KB | 17.3 KB |
| 19 | `wanaka_ko` | 寄了晕倒 | K.O. | 动态 + 行内 | 498.1 KB | 41.5 KB | 21.7 KB |
| 20 | `wanaka_sweat` | 慌得冒冷汗 | Sweating | 动态 + 行内 | 497.0 KB | 47.4 KB | 20.7 KB |
| 21 | `wanaka_sneaky` | 老六阴笑 | Scheming | 动态 + 行内 | 499.6 KB | 40.7 KB | 21.0 KB |
| 22 | `wanaka_hype` | 燃起来了 | Hype Fire | 动态 + 行内 | 493.7 KB | 42.0 KB | 22.4 KB |
| 23 | `wanaka_popcorn` | 吃瓜看戏 | Popcorn | 动态 + 行内 | 494.4 KB | 44.5 KB | 19.3 KB |
| 24 | `wanaka_love` | 比心太爱了 | Love It | 动态 + 行内 | 492.2 KB | 51.7 KB | 24.8 KB |
| 25 | `wanaka_cool` | 压墨镜装酷 | Cool Flex | 动态 + 行内 | 499.7 KB | 43.2 KB | 16.1 KB |
| 26 | `wanaka_rich` | 爆金币欧皇 | Jackpot | 动态 + 行内 | 499.9 KB | 44.0 KB | 22.3 KB |
| 27 | `wanaka_salute` | 含泪致敬 | Salute | 动态 + 行内 | 499.5 KB | 41.7 KB | 19.3 KB |
| 28 | `wanaka_tableflip` | 砸键盘掀桌 | Rage Quit | 动态 + 行内 | 386.7 KB | 48.6 KB | 18.7 KB |
| 29 | `wanaka_hide` | 躲箱子偷窥 | Box Peek | 动态 + 行内 | 412.5 KB | 44.5 KB | 19.6 KB |
| 30 | `wanaka_bonk` | 正义铁锤 | Bonk | 动态 + 行内 | 486.4 KB | 43.1 KB | 18.9 KB |
| 31 | `wanaka_cry` | 瀑布爆哭 | Ugly Cry | 动态 + 行内 | 491.9 KB | 46.1 KB | 17.0 KB |
| 32 | `wanaka_idea` | 灵光一闪 | Big Brain | 动态 + 行内 | 489.7 KB | 41.3 KB | 20.8 KB |
| 33 | `wanaka_gacha` | 开箱出金 | Loot Box | 动态 + 行内 | 488.8 KB | 40.5 KB | 20.8 KB |
