# !Libs - TurtleWow 插件共享库合集

TurtleWow (乌龟服) 1.12 客户端的插件共享库，包含 Ace/Ace2 框架、各类工具库，以及从客户端 DBC/MPQ 解析的最新地图数据。

---

## 安装方法

1. 下载本仓库（Code → Download ZIP）
2. 解压后将文件夹重命名为 `!Libs`（**必须用感叹号 `!` 开头**，确保优先加载）
3. 放入游戏目录 `Interface/AddOns/`
4. 重启游戏或 `/rl` 重载界面

```
WoW/
  Interface/
    AddOns/
      !Libs/              <-- 放这里，注意感叹号
        !Libs.toc
        README.md
        !MyLib/
          libs/
            LibMapOverlayData.lua   ★ 地图成果
            LibMapZoneData.lua      ★ 地图成果
            ...
        Ace/
        Ace2/
        Babble/
        ...其他库
```

> **注意**：GitHub 不允许 `!` 开头的仓库名，所以仓库叫 `-Libs`。下载后**必须改名为 `!Libs`**。

---

## ★ 地图数据成果

本仓库的核心成果是两个地图数据库，位于：

```
!MyLib/libs/LibMapOverlayData.lua   — 大地图覆盖层数据
!MyLib/libs/LibMapZoneData.lua      — 区域坐标 / 名称 / 小地图尺寸
```

数据来源于 TurtleWow 客户端 `patch-9.mpq` 的 DBC 文件和 BLP 瓦片逐个扫描验证，覆盖 **53 个区域、707 条覆盖层、1023 块瓦片全部通过 TexCoord 验证**。

---

## 如果你有自己的地图插件，怎么用？

### 方法一：直接引用全局变量（推荐）

把本仓库整个放到 `Interface/AddOns/!Libs/`，你的插件代码中直接访问：

```lua
-- 大地图覆盖层（迷雾揭示）
local overlays = LibMapOverlayData["Gilneas"]
for _, entry in ipairs(overlays) do
    local name, w, h, offX, offY = strsplit(":", entry)
    -- name: 子区域名, w/h: 贴图宽高, offX/offY: 在地图上的偏移位置
end

-- 小地图尺寸
local mapW, mapH = unpack(LibMapZoneData.minimap[5642])  -- Moonwhisper Coast

-- 区域名称
local zhName = LibMapZoneData.names_zhCN[5642]  -- "月语海岸"
local enName = LibMapZoneData.names_enUS[5642]  -- "Moonwhisper Coast"

-- 子区域在父地图上的位置
local data = LibMapZoneData.zones[5644]  -- Blackroot Village
-- data = { 父地图ID, 宽%, 高%, X%, Y% }
```

### 方法二：只取地图文件替换到你的插件

如果你不想用整个 `!Libs`，只需要复制这两个文件：

```
!MyLib/libs/LibMapOverlayData.lua
!MyLib/libs/LibMapZoneData.lua
```

放到你自己插件的目录里，在你的 `.toc` 或 `.xml` 中引用即可。

### 方法三：替换现有地图插件的数据

**pfUI 用户**：将 `LibMapOverlayData.lua` 中 `MapOverlayData` 表的内容，替换到 `pfUI/modules/turtle-wow.lua` 中的 `pfMapOverlayData` 表。

**其他地图插件**：找到插件中类似 `overlayData["ZoneName"] = { ... }` 的数据结构，用 `LibMapOverlayData.lua` 中的数据替换。

---

## 数据格式说明

### LibMapOverlayData.lua — 大地图覆盖层

53 个区域，707 条覆盖层条目。

```lua
MapOverlayData = {
    ["Gilneas"] = {
        "GILNEASCITY:320:256:89:105",
        --  名称     :宽 :高 :X偏移:Y偏移
    },
    ["Moonwhisper"] = { ... },
    ["Hyjal"] = { ... },
    ...
}

-- 导出变量（任选一个使用）：
LibMapOverlayData   -- 主表
zMapOverlayData     -- 兼容副本
mapOverlayData      -- 兼容副本
```

### LibMapZoneData.lua — 区域数据

```lua
LibMapZoneData = {
    -- 小地图尺寸: 77 条
    minimap = {
        [5179] = { 3666, 2442 },    -- [区域ID] = { 宽(码), 高(码) }
    },

    -- 子区域坐标: 182 条
    zones = {
        [5180] = { 5179, 27.45, 33.23, 23.6, 33.83 },
        -- [子区域ID] = { 父地图ID, 宽%, 高%, X%, Y% }
    },

    -- 英文区域名: 669 条
    names_enUS = {
        [5179] = "Gilneas",
    },

    -- 中文区域名: 484 条
    names_zhCN = {
        [5179] = "吉尔尼斯",
    },
}
```

---

## 包含的乌龟服新增区域

| 区域ID | 英文名 | 中文名 |
|--------|--------|--------|
| 5642 | Moonwhisper Coast | 月语海岸 |
| 5179 | Gilneas | 吉尔尼斯 |
| 5121 | Tel'Abim | 泰拉比姆 |
| 5581 | Northwind | 北风之地 |
| 5561 | Balor | 巴洛尔 |
| 5602 | Grim Reaches | 恐怖边境 |
| 5536 | Blackstone Island | 黑石岛 |
| 5225 | Thalassian Highlands | 萨拉斯高地 |
| 616 | Hyjal | 海加尔山 |
| 5640 | Timbermaw Hold | 木喉要塞 |
| 5641 | Windhorn Canyon | 风号峡谷 |
| 5722 | Thorn Gorge | 荆棘峡谷 |
| 5723 | Lower Karazhan Halls | 卡拉赞下层大厅 |
| 5734 | Frostmane Hollow | 冰鬃洞穴 |
| ...  | 以及更多 | |

---

## 地图优化内容

### 覆盖层精度优化
- **BLP 瓦片逐个扫描**：从 MPQ 读取每块 BLP 文件头获取实际尺寸，而非依赖不准确的 DBC 像素值
- **跨补丁瓦片处理**：正确处理 patch-6 ~ patch-9 之间的瓦片覆盖关系，避免加载旧版瓦片
- **8px 边缘瓦片支持**：适配 patch-9 引入的 8px 宽度边缘瓦片（原版最小 16px）
- **客户端 BLP bug 规避**：检测并跳过内容错误的瓦片（如 Tel'Abim TheJaggedIsles 的挤压贴图）
- **1023 块瓦片全量验证**：每块瓦片的 TexCoord 计算结果与实际 BLP 文件尺寸逐一比对

### 区域数据更新
- **新增区域全覆盖**：所有乌龟服新开区域的小地图尺寸、子区域坐标、中英文名称
- **小地图尺寸校准**：从 WorldMapArea.dbc 精确计算
- **完整中文翻译**：所有新增区域均提供中文名

### 解决的显示问题
- ✅ 大地图覆盖层割裂（区域之间缝隙/错位）
- ✅ 覆盖层纹理模糊（TexCoord 与 BLP 尺寸不匹配导致 GPU 压缩）
- ✅ 未探索区域迷雾揭示重叠渲染
- ✅ 乌龟服新增子区域与原版区域之间的割裂
- ✅ 原版区域中乌龟服扩展部分的割裂

---

## 数据来源

| 数据 | 来源 |
|------|------|
| 覆盖层尺寸/偏移 | `WorldMapOverlay.dbc` (patch-9) + BLP 瓦片扫描验证 |
| 区域坐标 | `WorldMapArea.dbc` (patch-9) |
| 区域名称 | `AreaTable.dbc` (patch-9) |
| 小地图尺寸 | `WorldMapArea.dbc` 坐标计算 |
| 中文翻译 | Babble-Zone + 手动翻译 |

---

## 库目录总览

```
!Libs/
├── !Libs.toc                    -- 插件入口
├── README.md                    -- 本文件
├── !MyLib/
│   ├── api/                     -- WoW/Lua API 兼容层
│   └── libs/
│       ├── libs.xml             -- 库加载清单
│       ├── LibStub.lua          -- 库加载器框架
│       ├── LibMapOverlayData.lua  ★ 地图覆盖层数据
│       ├── LibMapZoneData.lua     ★ 区域/小地图/名称数据
│       ├── LibItem-enUS-1.0.lua -- 物品英文名
│       ├── LibItem-Level-1.0.lua-- 物品等级/售价
│       ├── LibItem-buy-1.0.lua  -- 物品购买价
│       ├── LibMobHealthCache-1.0.lua -- 怪物血量缓存
│       └── LibSmoothStatusBar-1.0.lua -- 状态条平滑动画
├── Ace/                         -- Ace1 框架
├── Ace2/                        -- Ace2 框架
├── Babble/                      -- 本地化库 (Babble-Zone 等)
├── HealComm-1.0/                -- 治疗通讯库
├── LibSharedMedia-3.0/          -- 共享媒体资源库
├── ChatThrottleLib/             -- 聊天频率限制库
└── ...其他第三方库
```

★ 标记的是本次的地图数据成果。

---

## 许可

自由使用，欢迎集成到你的插件中。如有问题或建议，请提 Issue。
