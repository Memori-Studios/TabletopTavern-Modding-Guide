# 桌上谈兵模组制作指南

桌上谈兵支持通过模组来覆盖单位属性、派系颜色、英雄数据、英雄/派系的战斗加成、装备效果数值、商店与经济定价、敌方军队与驻军生成、种族被动调整、天气效果与概率、新的地图事件、新的派系、单位与英雄、本地化文本以及单位模型。除单位模型外，其余内容都只需纯文本文件，无需编写代码。本指南将介绍这些文件的格式。请参阅 [`ExampleMod/`](ExampleMod/) 文件夹，里面有一个完整可用的示例，你可以直接复制并修改；单位模型的示例见 [`ExampleUnitMod/`](ExampleUnitMod/)，新派系的示例见 [`ExampleRaceMod/`](ExampleRaceMod/)。

## 模组的存放位置

模组放在游戏存档目录下的 `Mods` 文件夹中：

- **Windows:** `%USERPROFILE%\AppData\LocalLow\MemoriStudios\TabletopTavern\Mods\`

每个模组都是一个独立的子文件夹：

```
Mods/
    MyModName/
        mod.json              <- required
        unit_overrides.json   <- optional
        race_overrides.json   <- optional
        hero_overrides.json   <- optional
        hero_bonus_rules.json <- optional
        gear_overrides.json   <- optional
        army_generation_rules.json <- optional
        economy_overrides.json <- optional
        race_bonus_overrides.json <- optional
        weather_overrides.json <- optional
        event_mods.json        <- optional，新的地图事件（见下文）
        race_definitions.json  <- optional，新的派系（见下文）
        unit_definitions.json  <- optional，新的单位（见下文）
        hero_definitions.json  <- optional，新的英雄（见下文）
        localization_overrides.json <- optional
        unit_visuals/          <- optional，新的单位模型（见下文）
```

一个文件夹必须包含 `mod.json` 才会被识别为模组。其他所有文件和 `unit_visuals` 文件夹都是可选的，只需包含你需要的文件即可。以下划线 `_` 开头的文件夹名（如 `_Template`）为保留名称，不会被加载为模组。

新模组在游戏首次发现时会自动启用。你可以使用游戏内的 **模组** 菜单（从主菜单进入）来启用/禁用模组并调整其加载顺序——当多个模组修改了相同的内容时，列表中位置更靠下的模组内容会覆盖位置更靠上的模组。 **所有改动不会立即生效，需要在下一次重启游戏时才会应用。**

如果你在 Steam 创意工坊订阅了某个模组，它会在你下次启动游戏时自动同步到本地的 `Mods` 文件夹中——从那一刻起，它的行为就和你手动安装的模组完全一样。

## `mod.json`

```json
{
    "displayName": "My Cool Mod",
    "author": "Your Name",
    "version": "1.0.0",
    "description": "What this mod does.",
    "workshopFileId": ""
}
```

`workshopFileId` 留空即可——首次将模组发布到 Steam 创意工坊时，该字段会自动填充，这样后续的发布操作会更新同一个项目，而不会创建重复项。

## `unit_overrides.json` — 单位属性

一个由条目组成的列表，每个条目以 `unitName` 为键。只需包含你想要修改的字段即可；该单位的其他所有属性将保持不变。每个值都以 **字符串** 形式书写，即使是数字和 true/false 也是如此。

```json
{
    "overrides": [
        {
            "unitName": "PeasantBowmen",
            "meleeAttack": "8",
            "armor": "10",
            "terrifying": "true"
        }
    ]
}
```

`unitName` 必须与现有单位的名称完全匹配（区分大小写）——完整列表请参阅下方的 [单位名称参考]。 覆盖一个不存在的 `unitName` 会被静默跳过（并在日志中生成一条警告）——此格式只能修改已有单位，无法添加新单位。

所有单位的原版数值见 [`unit_stats.csv`](unit_stats.csv)——每个单位一行，下表每个字段一列，字段名与 `unit_overrides.json` 完全一致。用表格软件打开即可查看修改前的原始数值。

可用字段:

| 字段 | 类型 | 备注 |
|---|---|---|
| `heroID` | int | 可选。设置后，该条目仅在使用该英雄的战役进行中生效，否则被跳过。由于游戏只有一张属性表，它会同时改变**双方军队**的这个单位：给一个敌方单位设置英雄限定的 `unitSize`，敌军也会以该规模上场。用它可以让 `unitType`、`unitSize`、`rarityTier`、`race` 或任何其他字段随英雄变化。属性表在指挥官界面选择英雄、载入战役以及返回主菜单时重建，因此自定义战斗使用原版单位。带 `heroID` 的条目与其他条目一样按文件顺序应用。 |
| `unitType` | enum | 近战`Melee`, 远程`Ranged`, 混合`Hybrid`, 炮兵`Artillery`, 建筑`Structure`。`Hybrid` 单位既能射击也能顶在近战线上：它们部署在前排，不会风筝走位，获得近战声望加成与近战装备，在自动结算战斗中使用近战数据作战，但仍然携带弓或投掷武器进行远程攻击。它们不会获得任何弹药加成，因此请给它们较小的 `ammunition` 数值。原版的混合单位为 `Berserkers`、`Cragflayers` 和 `KunoichiInfiltrators`。 |
| `unitSize` | enum | 步兵`Infantry`, 骑兵`Cavalry`, 巨兽`Monstrous`, 单个单位`SingleUnit`, 炮兵`Artillery` |
| `rarityTier` | enum | 普通`Common`, 罕见`Uncommon`, 稀有`Rare`, 传说`Legendary`。传说`Legendary`单位只能作为英雄的专属单位招募：专属单位包和羊肉酱汁给出的是英雄的 `signatureUnit`，其他卡包、城镇和战斗奖励都不会提供传说单位。要让你的传说单位可以招募，请在 `hero_overrides.json` 中把它设为某个英雄的 `signatureUnit`。敌军仍可能派出它：每一幕的最终战斗会抽取一支传说小队。 |
| `race` | enum | `IronLegion`, `Gruntkin`, `RavenHost`, `TaelindorForest`, `SanguineCourt`, `SakuraDynasty`, `DeepstoneHold`, `DrakosaurBrood`, `OlympianLeague`, `GreatMortality`, `ClockworkBarons`, `Special` - 将该单位移至该派系的收藏/军表中。不会改变单位的模型、图标或肖像，这些都会保持其原本的样子。 |
| `meleeAttack` | int | 近战技巧。每次挥砍的命中率为 `35 + (攻击方 meleeAttack - 防御方 meleeDefense) x 2` 百分比，限制在 10-90 之间。 |
| `meleeDefense` | int | 同一公式中的防御方数值。被侧翼攻击时，该数值按一半计算。 |
| `weaponStrength` | int | 每次近战命中的伤害，在目标护甲减免之前。没有伤害随机，翻倍即近战伤害翻倍。 |
| `armor` | int | 每次受击的减伤比例为 `armor / (armor + 100)`：100 护甲减半伤害，50 护甲减少三分之一。破甲攻击只受一半减伤。 |
| `hitPointsPerUnit` | int | 单个模型的生命值。小队总生命 = 此值 x `baseUnitCount`。必须为正数——零值或负值会被拒绝并保留原值。 |
| `baseUnitCount` | int | 满员时小队的模型数量。必须为正数——零值或负值会被拒绝并保留原值。 |
| `speed` | float | 移动速度。游戏内实际速度为此值除以 10，30 是缓慢的步兵，80 是骑兵。 |
| `leadership` | float | 士气上限，0-100。士气在战斗中持续消耗，降到 5 时小队会永久溃逃，所以领导力越高，溃逃前能承受的打击越多。每级声望 +5。 |
| `attackCooldown` | float | 所有单位近战挥砍的间隔秒数，包括远程单位（被近身后用此间隔挥砍）。越低越快。 |
| `chargeBonus` | int | 冲锋命中后 6 秒内，同时加到 `meleeAttack` 和 `weaponStrength` 上。进攻的小队在离目标最后 30 个单位时开始冲刺，接敌前冲刺至少 1 秒，冲锋才算命中。从侧面或背后冲锋，加成提高 50%。正面冲锋反大型小队会被挡下，没有任何效果。在森林或沼泽中、冲向驻军城门、或（仅大型单位）雨天时无法冲锋。冲锋命中后，小队进入疲惫状态 15 秒，恢复前无法再次冲锋。 |
| `chargeImpactDamage` | int | 冲锋撞倒的每个敌方模型所受的伤害，从侧面或背后冲锋时提高 50%。击退只在冲锋未被挡下、且目标未架盾时发生：大型撞小型必定击退，小型撞小型每个模型 15% 概率，小型撞大型不会击退。 |
| `chargeCount` | int | 已不再生效。小队没有冲锋次数上限，每次冲锋后改为疲惫 15 秒。该字段仍可读取，以便旧模组继续加载。 |
| `baseRange` | float | 远程与炮兵攻击的射程（世界单位）。也是法师的施法距离。纯近战单位忽略此值。 |
| `attackAccuracy` | float | 0-100 的百分比：每次射击瞄准目标而不是射空的概率。自由射击模式固定 -20，除非单位拥有 `steadyAim`。 |
| `missileStrength` | int | 每次远程命中的伤害，在目标护甲减免之前。包括箭矢、弩矢、子弹以及炮弹的直接命中。 |
| `rateOfFire` | float | 仅 `Artillery` 和 `Structure` 单位的射击间隔秒数，以及法师的施法间隔。普通 `Ranged` 和 `Hybrid` 射手忽略此值，固定 5 秒装填（拥有 `shotDiscipline` 时为 4 秒）。它是 `attackCooldown` 的远程对应项，后者是近战挥砍间隔。 |
| `ammunition` | int | 小队停火前能射出的弹药数。法师则是充能次数。驻军城门弓箭手忽略此值。 |
| `explosionDamage` | int | 仅 `Artillery`。炮弹落地时对 `explosionRange` 内每个模型造成的伤害。 |
| `explosionRange` | float | 仅 `Artillery`。爆炸半径（世界单位）。 |
| `explosionForce` | float | 仅 `Artillery`。爆炸把命中的模型抛飞的力度，越高抛得越远。 |
| `none`, `standardShields`, `armorPiercing`, `antiInfantry`, `antiLarge`, `terrifying`, `stalwart`, `outrider`, `swampCreature`, `forestDweller`, `chickenFlight`, `ethereal`, `bloodFrenzy`, `rage`, `emblazing`, `unstoppable`, `heavyShields`, `throwingAxes`, `armorSundering`, `monsterSlayer`, `forgefuryTempering`, `flamingAmmo`, `dragonsHoard`, `backStabbers`, `thickScales` | bool | 填写 `"true"` 或 `"false"`。`armorPiercing`、`antiInfantry` 和 `antiLarge` 随单位的攻击方式生效：在 `Melee` 与 `Hybrid` 单位上作用于近战（以及混合单位的投掷），在 `Ranged` 与 `Artillery` 单位上只作用于投射物和炮弹爆炸，近战时无效 |
| `shotDiscipline`, `overdraw`, `steadyAim`, `demolisher`, `powderReserves`, `deepQuivers` | bool | 远程特性——`shotDiscipline`（装填速度提升 20%）和 `overdraw`（射程 +15%）需要能够射击的单位；`steadyAim`（免除自由射击模式的命中率惩罚）对 `Ranged` 与 `Hybrid` 生效，但对 `Artillery` 无效，因为炮兵没有可切换的射击模式；`demolisher`（爆炸伤害与范围 +30%）和 `powderReserves`（弹药 +50%）仅对 `Artillery` 生效；`deepQuivers`（弹药 +500）仅对 `Ranged` 生效，对 `Hybrid` 无效，因为它们的弹药只是少量投掷武器 |
| `uninvitedGuests`, `restlessDead`, `earnTheirFreedom`, `masterlessBlade`, `slowGrowth`, `returnToTheGrove`, `prospectors`, `regeneration`, `noblePurse`, `garrisonDuty`, `feast`, `scavengers`, `graveRobbers`, `cryptKeepers`, `luckyCharm` | bool | 战役特性。仅在战役中对你自己的军队生效（无尽模式 March 除外）。写 `"false"` 可移除单位自带的特性。`earnTheirFreedom` 总会把该部队变为 Huskarls。 |
| `mudlarking`, `companyStore` | bool | 派系更新（Faction Update）带来的战役特性，规则与上一行相同。`mudlarking`（淘泥者 Mudlarks）：只要该部队存活，宝藏节点和篝火的“拾荒”会给出 4 件装备，而不是 3 件。`companyStore`（工厂工人 Mill Hands）：只要该部队存活，商店军械库中的每件装备便宜 1 金币，最低 1 金币。 |

派系更新中新派系的战斗特性（奥林匹斯同盟的祝福、大瘟疫的“蜂拥”等特性、发条男爵的“工人”“机械”和“锅炉爆炸”）没有对应字段，因此模组无法添加或移除它们。

### 单位名称参考

全部单位名称，按派系分组，以招募顺序排列（普通单位在前，传奇/怪兽单位在后）。这些名称同样适用于 `hero_overrides.json` 中的 `signatureUnit` 和 `startingArmyUnits`，以及 `hero_bonus_rules.json` 中的 `UnitName` 条件。

**钢铁军团**: `PeasantBowmen`, `LevySwordsmen`, `FieldPikemen`, `LandsknechtGreatswords`, `Arbalesters`, `MilanesePolearms`, `ImperialTemplars`, `DeepwoodRangers`, `BlackEagleHalberdiers`, `BorderlandRiders`, `HearthboundKnights`, `RoyalCavaliers`, `EisenmannRegiment`, `Ashguard`, `KaiserCannon`

**绿潮**: `GoblinRabble`, `GoblinScrapShooters`, `DireWolves`, `OrcRavagers`, `OrcImpalers`, `OrcStalkers`, `BogmawTroll`, `ArmoredDirewolves`, `StonehewerGiant`, `StonegulletEnforcers`, `FleshshredderFanatics`, `Direriders`, `Gobbopult`, `Meatgrinders`, `Siegeclaws`

**渡鸦军团**: `ThrallLevy`, `DriftwoodSkirmishers`, `SeawindSpears`, `Huskarls`, `Shieldmaidens`, `SkogarmadrArchers`, `Berserkers`, `Valkyries`, `VarangianGuard`, `SonsOfFenrir`, `Jomsvikings`, `AngelsOfDeath`, `DraugrBoltThrowers`

**泰伦铎幽林**: `SylvanArchers`, `ForestSpirits`, `AshwoodMilitia`, `AerindelGuard`, `Duskspears`, `MistweaverScouts`, `StarStriders`, `Veilpiercers`, `Treants`, `ElarionSentinels`, `SunspireBladelords`, `VeilkinDrakes`, `LorandelStarhurler`, `EmeraldAncient`

**血色王庭**: `UndeadLevies`, `BoneclatterSpears`, `FeralHounds`, `GravestoneImps`, `DeathhavenFiends`, `Nightriders`, `BoneshardArchers`, `CorpseClaws`, `MistWraiths`, `BlackWardens`, `Bloodsworn`, `BloodswornKnights`, `Shadelords`, `NecroticChimerae`

**樱王朝**: `AshigaruSpearmen`, `RoninWanderers`, `DaikyuCommoners`, `FootSamurai`, `NaginataOnna`, `KunoichiInfiltrators`, `DragonTachi`, `EmperorsArquebusiers`, `Hokoshu`, `KitsuneBlademasters`, `Oni`, `BanryuBombardiers`, `JoseonHwacha`, `GoldenSaru`

**深石堡**: `RiftpickLaborers`, `CrackshotCrossbows`, `Cragflayers`, `HelmwallDefenders`, `DrakefireRiflers`, `GrimfireGuns`, `ThunderhoofChargers`, `GrimazulAncients`, `GlyphstonePhalanx`, `StormForgedBattery`, `TheBulwark`, `AbyssalDelveknights`, `ForgewrathHammers`

**龙蜥部族**: `KoboldBrawlers`, `ScalebowKobolds`, `DireRaptors`, `VenomtailArchers`, `Brutes`, `Redhorns`, `RaptorRiders`, `TriceraPlatform`, `BlackDragon`, `Leviathans`, `StegoplateGuard`, `BloodCarnos`, `Kaiju`, `ObsidianScales`

**奥林匹斯同盟**: `Helots`, `Hoplites`, `Toxotai`, `Peltasts`, `Phalangites`, `Sphendonetai`, `Hippeis`, `SonsOfAres`, `ShieldsOfAthena`, `MinotaursOfTheLabyrinth`, `FiresOfHephaestus`, `AchillesMyrmidons`, `RidersOfTheDioscuri`, `Gorgon`, `Talos`

**大瘟疫**: `SewerSpears`, `SewerSlingers`, `Mudlarks`, `PitRats`, `SewerGuard`, `SewerCrossbows`, `Bellmen`, `PlagueDoctors`, `CaffaTrebuchet`, `PaleRiders`, `RatKing`, `TallDoctors`, `PyreKnights`, `Blackfangs`, `LeechEngine`

**发条男爵**: `MillHands`, `LineRifles`, `BayonetLine`, `ClockworkHounds`, `Boilermen`, `BlastingCrews`, `CompanyMarksmen`, `MountedRifles`, `CrankGun`, `MortarBattery`, `SteamWagon`, `SteamWalker`, `ClockworkColossus`, `SpiderCarriage`, `ClockworkAutomata`

**法师**（每个派系一名，顺序同上；不在 `unit_stats.csv` 中）: `HexenjagerMage`, `GutrotShaman`, `Cairnwitch`, `NytherialSeer`, `SableConsort`, `OnmyojiDiviner`, `Glyphwright`, `QuakescaleElder`, `PriestessOfAthena`, `Apothecary`, `ArcEngineer`

**仅限召唤**（无法招募，只能由狮盾泰隆的专属法术召唤上场）: `NemeanLion`

**已退役**（不会再出现在任何地方，保留它们是为了让旧存档仍能读取）: `Hypaspists`, `SewerSappers`, `Torchbearers`, `BrassGuard`

**特殊** (garrison structures, not recruitable): `ArchersOfApollo`, `Gate`

## `race_overrides.json` — 派系颜色

一个由条目组成的列表，每个条目以 `race`为键。 与单位覆盖不同的是，**三种颜色必须一起指定** — 不能只修改其中一种而保持其他颜色不变，因为在此格式中，颜色没有天然的"未指定"值。

```json
{
    "overrides": [
        {
            "race": "IronLegion",
            "primaryColor": { "r": 0.1, "g": 0.2, "b": 0.8, "a": 1.0 },
            "secondaryColor": { "r": 0.9, "g": 0.9, "b": 0.9, "a": 1.0 },
            "accentColor": { "r": 1.0, "g": 0.85, "b": 0.0, "a": 1.0 }
        }
    ]
}
```

`race` 必须是以下之一：`IronLegion`, `Gruntkin`, `RavenHost`, `TaelindorForest`, `SanguineCourt`, `SakuraDynasty`, `DeepstoneHold`, `DrakosaurBrood`, `OlympianLeague`, `GreatMortality`, `ClockworkBarons`。颜色通道取值范围为 0-1 的浮点数，而非 0-255。

通过这种方式只能覆盖颜色——种族的底层模型/预制体以及地图区域无法通过此文件更改。

## `hero_overrides.json` — 英雄阵容数据

一个由条目组成的列表，每个条目以 `heroID` （1-22）为键。与单位覆盖的模式相同，采用稀疏覆盖——只需包含你想要修改的内容即可。17-22 号英雄随派系更新加入：17 狮盾泰隆和 18 德尔斐的卡珊德拉（奥林匹斯同盟），19 阴沟之王莫特和 20 葬火匠科尔文（大瘟疫），21 奥古斯都·索恩和 22 海丝特·考格莱特（发条男爵）。

```json
{
    "overrides": [
        {
            "heroID": "1",
            "startingGold": "20",
            "startingArmyUnits": ["LevySwordsmen", "LevySwordsmen", "PeasantBowmen"]
        }
    ]
}
```

可用字段：

| 字段 | 类型 | 备注 |
|---|---|---|
| `heroName`, `heroDescription` | string | 这些是本地化键值，而非直接的显示文本 |
| `heroPrefabName` | string | 尽管名称如此，它同样是本地化键值——对应英雄的背景故事文本 |
| `heroBonusDescription` | string array | 本地化键值，**必须正好两个条目**，详见下文 |
| `unlockCondition`, `demoUnlockCondition` | enum | `None`, `NotAvailableInDemo`, `DiscordExclusive`, `NewsletterExclusive`, `HeroCompletion` |
| `startingGold` | int | |
| `signatureUnit` | enum (`UnitName`) | 必须是已存在的单位 |
| `startingArmyUnits` | array of `UnitName` | 任何无法识别的单位名称条目都会被跳过，其余条目仍然生效 |

`heroID` 和英雄的 `race`（派系）无法更改——`heroID` 是查找键，而每个英雄在战役生成时已与其派系永久绑定。

### 修改英雄文本

由于这些字段是键值而非文本，修改玩家实际读到的内容有两种方式，通常你需要的是第一种：

- **若只想改写现有英雄的文字**，完全不用动 `hero_overrides.json`，改为在 [`localization_overrides.json`](#localization_overridesjson--文本与翻译) 中覆盖*该键值背后的文本*。查出英雄当前使用的键值（`_Template/` 中导出的模板文件已列出），然后为该键值填入你的新文本。
- **若想让英雄指向你自己新建的键值**，则需要在此处设置字段，*并且*在 `localization_overrides.json` 中定义该键值。这两步必须同时进行：一个没有对应文本的键值会直接显示为键值本身，并且每次界面刷新都会输出一条报错。

`heroBonusDescription` 还有一条额外规则。游戏以 `名称: 描述` 的形式显示每条加成，但英雄只存储*描述*键值，**名称键值是由它推导出来的**——把键值中的 `heroBonusDescription` 替换为 `heroBonusTitle`。因此 `heroBonusDescription1` 对应 `heroBonusTitle1`。如果你自创的键值不包含 `heroBonusDescription` 这段文本，就无法推导出名称，该加成将只显示描述、没有名称前缀。若想同时自定义名称，请遵循该命名约定，例如使用 `myModHeroBonusDescriptionA` 与 `myModHeroBonusTitleA`，并同时定义两者。

该数组必须正好包含两个条目，且都不能为空。否则整个字段会被拒绝并输出警告，英雄保留原有的加成键值。

## `hero_bonus_rules.json` — 英雄与派系战斗加成

这是功能最强大也最复杂的一个文件。它用于替换每位英雄在战斗中提供的数值加成（即他们的被动能力），以及已实装的派系全局被动（樱王朝的"全军同种族"加成）。

**重要提示：与其他三个文件不同，规则列表并非逐字段合并。 ** 如果你的文件为某个 `heroID` 写了*任何* `statRules` 条目, 这些条目将**替换该英雄的整套属性规则集**——而不仅仅是在原有基础上添加。 `attributeRules`（针对每位英雄）和 `factionRules`（针对每个派系）也是如此。如果你想调整英雄的某项加成而又不想丢失其他加成，请在你的文件中包含该英雄的所有规则，并在此基础上应用你的修改。

```json
{
    "statRules": [
        { "heroID": "1", "localizationKey": "heroBonusTitle2", "condition": { "filterKind": "Unconditional" }, "stat": "ChargeBonus", "magnitudeKind": "Flat", "value": "5" },
        { "heroID": "1", "localizationKey": "heroBonusTitle1", "condition": { "filterKind": "RarityTier", "requiredRarityTier": "Rare" }, "stat": "MeleeAttack", "magnitudeKind": "Flat", "value": "4" },
        { "heroID": "1", "localizationKey": "heroBonusTitle1", "condition": { "filterKind": "RarityTier", "requiredRarityTier": "Rare" }, "stat": "Leadership", "magnitudeKind": "Flat", "value": "10" }
    ],
    "attributeRules": [
        { "heroID": "4", "localizationKey": "heroBonusTitle7", "condition": { "filterKind": "UnitName", "unitNames": ["OrcRavagers"] }, "grantedAttribute": "Terrifying" }
    ],
    "factionRules": [
        { "race": "SakuraDynasty", "localizationKey": "SakuraDynastyBonusDescription", "stat": "MeleeAttack", "magnitudeKind": "Flat", "value": "4" },
        { "race": "SakuraDynasty", "localizationKey": "SakuraDynastyBonusDescription", "stat": "Leadership", "magnitudeKind": "Flat", "value": "20" }
    ]
}
```

### `statRules` 条目字段

| 字段 | 类型 | 备注 |
|---|---|---|
| `heroID` | int | 提供此加成的英雄 |
| `localizationKey` | string | 用于在 UI 中显示加成名称的本地化键值 |
| `condition` | object | 见下方"条件"部分 |
| `stat` | enum (`UnitStat`) | `MeleeAttack`, `MeleeDefense`, `WeaponStrength`, `Accuracy`, `Range`, `MissileStrength`, `HitPoints`, `Speed`, `Armor`, `ChargeBonus`, `Leadership`, `Ammunition`, `ChargeImpactDamage`, `AttackCooldown`, `ChargeCount`, `RateOfFire`, `ExplosionDamage`, `ExplosionRange`, `ExplosionForce`。这里使用的是 `UnitStat` 名称，而不是 `unit_overrides.json` 的字段名：`HitPoints` 对应 `hitPointsPerUnit`，`Accuracy` 对应 `attackAccuracy`，`Range` 对应 `baseRange`。`AttackCooldown` 和 `RateOfFire` 的单位是秒，因此负数 `value` 会让单位更快；结果不会低于 0.1。`RateOfFire` 与单位字段一样，只影响读取它的单位：炮兵和法师。`ExplosionRange` 和 `ExplosionForce` 只影响实时战斗，不影响自动结算（自动结算没有这些机制的模型）。`ChargeCount` 仍可读取，但已不再生效（见上方 `chargeCount`）。`BaseUnitCount` 与其他属性不同：它在招募小队时应用并写入存档，因此必须是 `Flat`，不能使用 `EnemyRace` 或 `ActFaction` 条件，也不能作为派系规则（违反这些的规则会被加载器跳过）。招募卡、召唤预览和血条都使用同一个数量。`unitType`、`unitSize`、`rarityTier` 和 `race` 不是属性；要让它们随英雄变化，请在 `unit_overrides.json` 中使用带 `heroID` 的条目。 |
| `magnitudeKind` | enum | `Flat` (直接加上 `value`) or `PercentOfCurrentValue` (加上 `value` × 该属性的当前值 - 例如 `0.5` 表示 +50%) |
| `value` | float | |

### `attributeRules` 条目字段

与 `statRules` 相同，区别在于没有 `stat`/`magnitudeKind`/`value`字段，取而代之的是一个单独的`grantedAttribute` (enum)——英雄会将此属性赋予符合条件的单位（若该单位尚未拥有此属性）。有效值：`StandardShields`, `ArmorPiercing`, `AntiInfantry`, `AntiLarge`, `Terrifying`, `Stalwart`, `Outrider`, `SwampCreature`, `ForestDweller`, `ChickenFlight`, `Ethereal`, `BloodFrenzy`, `Rage`, `Emblazing`, `Unstoppable`, `HeavyShields`, `ThrowingAxes`, `ArmorSundering`, `MonsterSlayer`, `ForgefuryTempering`, `FlamingAmmo`, `DragonsHoard`, `BackStabbers`, `ThickScales`, `BloodDrinker`，以及战役特性 `UninvitedGuests`, `RestlessDead`, `EarnTheirFreedom`, `MasterlessBlade`, `SlowGrowth`, `ReturnToTheGrove`, `Prospectors`, `Regeneration`, `NoblePurse`, `GarrisonDuty`, `Feast`, `Scavengers`, `GraveRobbers`, `CryptKeepers`, `LuckyCharm`, `Mudlarking`, `CompanyStore`。

### `factionRules` 条目字段

结构与 `statRules`相同，但以 `race` 而非  `heroID`为键，且没有 `condition` （派系加成在其军队构成要求满足后便会作用于所有单位——目前仅实现了"全军同一种族"这一条件，且只对樱王朝生效）。

### Conditions 条件

每个 `condition` 对象都有一个 `filterKind`字段，根据其取值，还需搭配一到两个额外字段：

| `filterKind` | 额外字段 | 含义 |
|---|---|---|
| `Unconditional` | none | 适用于所有单位 |
| `RarityTier` | `requiredRarityTier`: `Common`/`Uncommon`/`Rare`/`Legendary` | 仅适用于该稀有度的单位 |
| `UnitName` | `unitNames`: array of `UnitName` | 仅适用于列表中列出的单位 |
| `UnitTag` | `tag`: string | 适用于匹配指定标签的单位——目前可用的标签有 `"Goblin"`、`"MeleeInfantry"`（该标签同时涵盖 `Hybrid` 与 `Melee` 单位）、`"GruntkinMelee"`（绿潮所有 `Melee` 或 `Hybrid` 单位，`"Goblin"` 标签的单位除外）、`"DeepstoneMeleeInfantry"`（深石堡中 `"MeleeInfantry"` 涵盖的所有单位）、`"Blessed"`（带有奥林匹斯同盟祝福的所有单位）、`"RatFolk"`（大瘟疫的鼠人单位）、`"OrderHuman"`（大瘟疫的教团单位：`Bellmen`、`PlagueDoctors`、`CaffaTrebuchet`、`PaleRiders`、`TallDoctors`、`PyreKnights`、`Apothecary`）、`"Worker"` 或 `"Machine"`（带有该特性的发条男爵单位） |
| `UnitType` | `unitTypes`: array of `UnitType` | 适用于所列类型的单位 |
| `UnitSize` | `unitSizes`: array of `UnitSize` | 适用于所列规模的单位 |
| `EnemyRace` | `requiredEnemyRace`: a `Race` | 仅在与该派系作战时生效 |
| `ActFaction` | 无 | 仅在剧情幕战斗中对抗该幕的派系时生效；驻军战斗、长征（March）、每日挑战和自定义战斗中不生效 |

## `gear_overrides.json` — 装备效果数值

一个由条目组成的列表，每个条目以 `gearID`为键。只有一个字段可以覆盖：`gearModifierValue`，即每件装备效果所基于的数值——武装刀剑的 [近攻]加成、长弓的[射程]加成、普通建造者的金币折扣等等。该数值与装备游戏内提示框中显示的值一致，因此覆盖它会同时更新提示框和实际效果。

```json
{
    "overrides": [
        { "gearID": "ArmingSwords", "gearModifierValue": "10" },
        { "gearID": "Longbows", "gearModifierValue": "35" }
    ]
}
```

如果某件装备的效果是直接解锁某项功能而非数值加成（例如钻锋箭矢赋予 [破甲] 能力、铁库的利息翻倍），则没有有意义的数值可供修改——覆盖这类装备不会产生任何效果，因为没有地方会读取这个值。`gearID` 必须是以下之一：

`ArmingSwords`, `BucklerShields`, `Longbows`, `Glaives`, `ConscriptionOrders`, `TexanBBQ`, `JoustingLances`, `GnomishArmorers`, `DiamondTippedArrows`, `WellHonedAxes`, `RingoftheElvenKing`, `RavensEye`, `BallisticCharts`, `Turkey`, `HeavyWeapons`, `Shungite`, `WarDrums`, `TowerShields`, `IronBank`, `OmenofFamine`, `OrnateRing`, `ThePotato`, `Cauldron`, `DwarvenTaxCollectors`, `CommonBuilder`, `UncommonBuilder`, `RareBuilder`, `PrivateeringPapers`, `CookieAndFowlCard`, `BraceletoftheSunGoddess`, `BearSpray`, `LuckyHorseshoe`, `RiverTrout`, `MichaelsSecretStuff`, `Mitre`, `ChugJug`, `PumpkinPie`, `AuraFarming`, `NorthernLooters`, `JailersKey`

通过这种方式只能覆盖数值——装备的名称、稀有度以及是否在商店中禁用无法通过此文件更改。

## `army_generation_rules.json` — 敌方军队与驻军生成

**此文件的工作方式与上述其他文件不同。 ** 单位属性、装备等是你可以逐字段修改的扁平数据。而敌方军队构成是一个分支决策（取决于哪个章节/幕、是否为最终战、你已战斗的次数、难度），因此此文件是一个 **按从上到下顺序匹配的规则列表**——第一个所有条件都匹配的规则胜出。你的规则会在游戏内置规则之前被检查，因此要修改某个特定情况，只需为它编写一条特定规则；你没有覆盖的任何情况都会原封不动地沿用游戏的默认平衡。规则中未填写的字段意味着无论该字段取何值都会匹配。

**请尽可能具体。** 设置的字段越少的规则匹配的情况就越多——例如，一条只设置了 `"board": 1` 的规则 (没有 `finalBattle`，没有战斗次数范围) 将覆盖所有章节一 的情况，包括最终战。下面导出的模板是完全具体的（每个确切情况对应一条规则）——请从中复制你想要更改的行，而不要从头编写规则。

```json
{
    "enemyArmyRules": [
        {
            "board": 1,
            "finalBattle": false,
            "battlesFoughtMin": 7,
            "tierCounts": [ { "tier": 1, "count": 3 }, { "tier": 2, "count": 2 }, { "tier": 3, "count": 2 } ]
        }
    ],
    "townGarrisonRules": [
        {
            "townSize": "City",
            "bookNumber": 1,
            "difficultyImperator": false,
            "tierCounts": [ { "tier": 1, "count": 2 }, { "tier": 2, "count": 2 }, { "tier": 3, "count": 2 } ]
        }
    ],
    "enemyPrestigeRules": [
        { "actNumber": 2, "enhanced": true, "chancePerSquad": "0.35", "maxPrestigedSquads": "3", "prestigeTwoChance": "0.20" }
    ]
}
```

这三个数组彼此独立，且均为可选——模组可以只提供其中一个。

### `enemyArmyRules` 条目字段

| 字段 | 类型 | 备注 |
|---|---|---|
| `board` | int | 必填——哪个战役章节/幕 |
| `finalBattle` | bool | 必填 |
| `knightDifficulty` | bool | 可选——省略则匹配任意难度。仅对最终战有意义；原版游戏在普通战斗中忽略此字段 |
| `battlesFoughtMin` | int | 可选——下限（大于等于此值） |
| `battlesFoughtMax` | int | 可选——上限（小于此值）。仅对普通（非最终）战斗有意义；原版游戏在最终战中忽略战斗次数 |
| `tierCounts` | array of `{tier, count}` | 必填——从各单位稀有度等级中抽取多少个编队（1=普通，2=罕见，3=稀有，4=传奇） |

### `townGarrisonRules` 条目字段

| 字段 | 类型 | 备注 |
|---|---|---|
| `townSize` | enum | 必填 —— `Village`（村庄）, `Castle`（城堡）, `City`（城市） |
| `bookNumber` | int | 必填 |
| `difficultyImperator` | bool | 可选——省略则匹配任意难度 |
| `tierCounts` | array of `{tier, count}` | 必填，结构与上文相同 |

### `enemyPrestigeRules` 条目字段

控制生成的敌方编队以已获得威望等级状态出现的概率（公爵难度及以上）。此处没有除幕数和难度以外的条件——所有字段均为必填。

| 字段 | 类型 | 备注 |
|---|---|---|
| `actNumber` | int | 必填 |
| `enhanced` | bool | 必填 - `true` 表示帝王+难度的概率， `false` 表示公爵/男爵难度 |
| `chancePerSquad` | float | 每个编队以晋升状态出现的概率（0-1） |
| `maxPrestigedSquads` | int | 每支军队中晋升编队的数量上限 |
| `prestigeTwoChance` | float | 已升级编队为 2级威望而非 1级的概率（0-1） |

如果没有任何规则（无论是你的还是游戏默认的）匹配到某个棋盘/幕，游戏会自动采用保底方案： `enemyArmyRules`/`townGarrisonRules` 会为该情况生成一支空军队/空驻军（并在日志中记录一条警告——这与未打模组的游戏请求一个不存在的棋盘时的行为一致），而 `enemyPrestigeRules` 会回退到原版游戏 3幕中最接近的那一档，而不是完全禁用晋升机制。这意味着你可以为新添加的章节 4+ 添加规则，而无需同时为其定义晋升规则。

## `economy_overrides.json` — 商店与经济数值

涵盖游戏中的各项金币花费与概率：单位和城镇招募费用、装备和消耗品商店价格、卡包价格、消耗品掉落概率、城镇赏金金币、银行利息，以及战斗/事件的金币奖励。 **以下九个部分彼此独立且均为可选**——模组只需提供自己需要的部分，与 `army_generation_rules.json`一样。

```json
{
    "unitTierCosts": [
        { "tier": "4", "cost": "80" }
    ],
    "townRecruitCosts": [
        { "townSize": "City", "cost": "30" }
    ],
    "gearRarityCosts": [
        { "gearRarity": "Rare", "cost": "10" }
    ],
    "consumableRarityCosts": [
        { "consumableRarity": "Legendary", "cost": "45" }
    ],
    "cardPackPrices": [
        { "packID": "1", "price": "8" }
    ],
    "consumableDropOdds": [
        { "actNumber": "1", "consumable": "LambSauce", "weight": "5" }
    ],
    "townBountyRanges": [
        { "townSize": "Village", "min": "6", "max": "10" }
    ],
    "bank": { "maxInterest": "8" },
    "battleRewards": { "hordeReward": "10" }
}
```

### `unitTierCosts` — 按稀有度等级招募单位

| 字段 | 类型 | 备注 |
|---|---|---|
| `tier` | int | 1-4, 1-4，与上文中 `tierCounts` 的等级编号相同（1=普通，2=罕见，3=稀有，4=传奇） |
| `cost` | int | 招募该等级单位所需的金币费用 |

### `townRecruitCosts` — 从城镇招募驻军单位

| 字段 | 类型 | 备注 |
|---|---|---|
| `townSize` | enum | `Village`, `Castle`, `City` ——与上文中 `townGarrisonRules` 的值相同 |
| `cost` | int | |

### `gearRarityCosts` — 在商店购买装备

| 字段 | 类型 | 备注 |
|---|---|---|
| `gearRarity` | enum | 仅限`Common`（普通）, `Uncommon`（罕见）, `Rare`（稀有） ——与消耗品不同，装备没有传奇稀有度 |
| `cost` | int | |

### `consumableRarityCosts` — 在商店购买药水/消耗品

| 字段 | 类型 | 备注 |
|---|---|---|
| `consumableRarity` | enum | `Common`（普通）, `Uncommon`（罕见）, `Rare`（稀有）, `Legendary` （传奇）|
| `cost` | int | |

### `cardPackPrices` — 购买卡包

| 字段 | 类型 | 备注 |
|---|---|---|
| `packID` | int | `0`=Gear Pack, `1`=Card Pack 1, `2`=Card Pack 2, `3`=Card Pack 3, `4`=Card Pack 4 |
| `price` | int | |

### `consumableDropOdds` — 商店/奖励消耗品出现概率

每个条目是一个相对权重（而非百分比），表示该消耗品在当前幕所有可用消耗品中出现的可能性——权重越高越常见。权重只需要彼此相对设置即可，因此你无需为了改变某一项物品的稀有度而重新平衡所有条目。

| 字段 | 类型 | 备注 |
|---|---|---|
| `actNumber` | int | 1-3 |
| `consumable` | enum (`ConsumableEnum`) | `MinorHealth`（小生命）, `MajorHealth`（大生命）, `Prestige`（威望）, `Duplicate`（复制）, `NewUnit`（新单位）, `Alchemist`（炼金）, `Rewind`（回溯）, `TrialofGrasses`（荒草试炼）, `FateshineElixir`（命辉灵药）, `RunewellNectar`（符文井甘露）, `LambSauce`（羊肉酱）, `ManaDraught`（法力药水，仅限法术更新版本；此前的版本会忽略） |
| `weight` | float | |

### `townBountyRanges` — 城镇掠夺金币

与本文件中其他地方的稀疏字段不同，** `min` 和 `max` 必须一起提供** ——一个范围需要两端都有值才有意义。 `max` 必须大于或等于 `min`，否则该条目会被拒绝（记录为警告）而非应用，因为无效的范围会在下次生成该规模的城镇时导致游戏崩溃。

| 字段 | 类型 | 备注 |
|---|---|---|
| `townSize` | enum | `Village`, `Castle`, `City` |
| `min` | int | 下限（大于等于此值） |
| `max` | int | 上限（小于此值） |

### `bank` — 回合结束利息

单个对象，而非列表。两个字段彼此独立，均为可选。

| 字段 | 类型 | 备注 |
|---|---|---|
| `maxInterest` | int | 每回合通过利息获得的金币上限，不含在此基础上叠加的装备加成（矮人税官、铁库等） |
| `potionRewardsOdds` | int | 战斗后获得额外消耗品的百分比概率（0-100） |

### `battleRewards` — 战后金币

单个对象，而非列表。每个字段彼此独立，均为可选。

| 字段 | 类型 | 备注 |
|---|---|---|
| `ransomCaptivesReward` | int | 每名俘虏的赎金 |
| `skirmishReward` | int | 赢得一场遭遇战的基础金币 |
| `hordeReward` | int | 赢得一场大战的基础金币 |

## `localization_overrides.json` — 文本与翻译

按语言替换任意本地化键值背后的显示文本。游戏中显示为文本的内容都可以借此重命名或重新翻译——包括 `hero_bonus_rules.json` 中由 `localizationKey` 引用的**加成名称**、`hero_overrides.json` 中的英雄姓名/描述/背景故事键值，以及其他任何界面、事件或背景故事文本。

这是一个扁平的条目列表，每个条目包含 `locale`（语言）、`key`（键值）和要显示的 `text`（文本）。（之所以采用扁平列表而非按语言嵌套，是由游戏解析这些文件的方式决定的。）

```json
{
    "overrides": [
        { "locale": "en", "key": "heroBonusTitle2", "text": "Inspiring Presence" },
        { "locale": "zh", "key": "heroBonusTitle2", "text": "鼓舞人心" },
        { "locale": "en", "key": "exampleCustomBonusName", "text": "Example Custom Bonus" }
    ]
}
```

| 字段 | 类型 | 备注 |
|---|---|---|
| `locale` | string | 该文本适用的语言代码。想覆盖哪种语言就为其各添加一个条目——支持的代码见下方列表。 |
| `key` | string | 要替换的本地化键值。可以是已有的键值（用于重命名或重新翻译游戏中已显示的内容），也可以是你自创的全新键值。 |
| `text` | string | 要显示的文本。 |

支持的语言代码：`en`（英语）、`de`（德语）、`es`（西班牙语）、`fr`（法语）、`ja`（日语）、`ko`（韩语）、`ru`（俄语）、`zh`（简体中文）、`zh-Hant`（繁体中文）。代码必须完全匹配。

**覆盖已有键值**会改变该文本在游戏中出现的所有位置。例如 `heroBonusTitle2` 是埃德里克·维尔沃德冲锋加成的名称，上面的条目会在任何显示它的地方将其重命名。

**自创新键值**才是实现自定义加成的关键。`hero_bonus_rules.json` 要求每条规则都有一个 `localizationKey`，通常你只能复用某位现有英雄的加成名称。改为让规则指向你自己的键值（例如 `"localizationKey": "exampleCustomBonusName"`），并在此处定义该键值——这样你的加成就有了专属名称。对于加成标题这类纯名称条目，只写名称即可，数值部分由游戏单独绘制。

**语言回退。** 如果玩家所用语言没有某个键值的条目，游戏会回退到你为同一键值提供的 `en` 条目，之后才会回退到游戏自带的文本。因此，只提供英文的模组对所有玩家都能生效——被重命名的英雄在任何语言下都会保留新名称，而不会退回原名。想要翻译，再为其他语言补充条目即可。

覆盖只按 `key` 匹配，与是哪个游戏内文本表发起的请求无关。主界面文本表、事件文本和背景故事文本都同样适用。反过来说：如果同一个键值存在于多个表中，一条覆盖条目会同时改变它们。定义了却从未被引用的键值不会显示在任何地方，也无害。

### 关键词标签

方括号用来标记游戏关键词：属性、特性、单位类别、状态或稀有度。游戏会为它们上色，并在大多数界面上于玩家悬停时显示释义。请写关键词的 id，而不是显示名称：

| 你写的 | 显示效果 | 备注 |
|---|---|---|
| `[Accuracy]` | 精准度 | 显示该关键词在玩家当前语言下的名称 |
| `[MeleeAttack\|近战攻击力]` | 近战攻击力 | 竖线后是你自己的措辞；颜色和悬停仍由 id 决定 |
| `[Terror]` | 恐吓 | Terrifying 关键词的旧别名，显示 Terrifying 的名称；想保留“恐惧”一词请写 `[Terrifying\|恐惧]` |

当句子需要不同的词形时就使用竖线写法。可用的 id 包括本指南其他部分使用的属性、特性和状态名称（`MeleeAttack`、`ArmorPiercing`、`StandardShields`、`InForest` 等）、稀有度（`Common`、`Uncommon`、`Rare`、`Legendary`），以及单位类别 `Ranged`、`Melee`、`Cavalry`、`Monstrous`、`SingleUnit` 和 `Undead`。

使用 id 之前写成的文本仍然有效，前提是方括号里是该关键词在对应语言下的确切显示名称（例如英文的 `[Melee Attack]`）。既不匹配 id 也不匹配名称的方括号会连同括号一起按普通文本显示。像 `+4`、`-10%` 这样带符号的数字会自动上色。

## `race_bonus_overrides.json` — 种族被动调整

每个可玩种族都有一项独特的战场被动（哥布林族的“碾压狂潮”、血色宫廷的无惧等等）。此文件可以让你重新平衡这些被动的**数值**——加成有多大、可叠加多少层、积累有多快、持续多久。它**不能**改变被动的触发方式，也不能创造新的被动；触发逻辑是固定的，你只能调整它的数值。

奥林匹斯同盟、大瘟疫和发条男爵的被动在此文件中还没有对应的区块，因此暂时无法在这里调整它们的数值。

每个种族是一个独立的区块，区块内的每个字段都是可选的——只设置你想改动的数值，其余保持默认值。整个种族区块可以省略，以保持该种族不变。

```json
{
    "gruntkin":        { "weaponStrengthPerStack": "8", "maxStacks": "5" },
    "drakosaurBrood":  { "weaponStrengthPerStack": "10" },
    "taelindorForest": { "rangedBonusCap": "30" },
    "sakuraDynasty":   { "meleeAttackPerStage": "6", "maxStages": "4" },
    "deepstoneHold":   { "weaponStrengthPerDeath": "3" },
    "ironLegion":      { "clampDurationSeconds": "15" },
    "ravenHost":       { "meleeAttackBonus": "25", "durationSeconds": "25" },
    "sanguineCourt":   { "immuneToTerror": "false" }
}
```

计时/阈值类字段（`updateInterval`、`secondsPerStage`、`durationSeconds`、`clampDurationSeconds`、`healthThreshold`）必须**大于零**——无效的值会被拒绝（记录为警告）并保留默认值。加成数值以及叠加层数/阶段上限可以设为 `0`，从而实质上关闭该被动。

### `gruntkin` — 碾压狂潮

每支生命值高于阈值的其他哥布林小队，都会为整支军队提供可叠加的武器强度加成。

| 字段 | 类型 | 默认值 | 备注 |
|---|---|---|---|
| `weaponStrengthPerStack` | int | 5 | 每支符合条件的友军提供的武器强度 |
| `maxStacks` | int | 4 | 叠加上限（默认最高 +20） |
| `healthThreshold` | float | 0.5 | 小队需超过的最大生命值比例（0.5 = 高于 50%） |
| `updateInterval` | float | 1.0 | 重新计算的间隔秒数 |

### `drakosaurBrood` — 群体本能

每有一支其他龙兽小队攻击同一敌方小队，本小队就获得可叠加的武器强度加成。

| 字段 | 类型 | 默认值 | 备注 |
|---|---|---|---|
| `weaponStrengthPerStack` | int | 8 | 每支协同攻击的小队提供的武器强度 |
| `maxStacks` | int | 2 | 叠加上限（默认最高 +16） |
| `updateInterval` | float | 0.5 | 重新计算的间隔秒数 |

### `taelindorForest` — 猎手的耐心

小队静止不动时，每一跳都会积累加成直至上限；远程小队积累命中，近战小队积累武器强度。移动或冲锋会清除已积累的加成。

| 字段 | 类型 | 默认值 | 备注 |
|---|---|---|---|
| `rangedBonusPerTick` | int | 3 | 每跳获得的命中（远程小队） |
| `meleeBonusPerTick` | int | 2 | 每跳获得的武器强度（近战小队） |
| `rangedBonusCap` | int | 20 | 命中积累上限 |
| `meleeBonusCap` | int | 12 | 武器强度积累上限 |
| `updateInterval` | float | 1.0 | 每跳的秒数 |

### `sakuraDynasty` — 剑圣之眼

持续的近战会分阶段提供近战攻击；脱离战斗则重置。

| 字段 | 类型 | 默认值 | 备注 |
|---|---|---|---|
| `meleeAttackPerStage` | int | 5 | 每达到一个阶段提供的近战攻击 |
| `secondsPerStage` | float | 10.0 | 每个阶段所需的持续战斗秒数 |
| `maxStages` | int | 3 | 阶段上限（默认 30 秒后最高 +15） |
| `updateInterval` | float | 1.0 | 检查的间隔秒数 |

### `deepstoneHold` — 誓约铭刻

小队中每有一名单位阵亡，都会永久强化幸存者。整场战斗中无上限叠加。

| 字段 | 类型 | 默认值 | 备注 |
|---|---|---|---|
| `weaponStrengthPerDeath` | int | 2 | 每次阵亡为幸存者永久提供的武器强度 |

### `ironLegion` — 钢铁意志

当小队首次进入“动摇”士气时，其士气会在一段缓冲时间内被固定在该状态而不崩溃。（被固定到的士气档位是固定的，无法修改——只有持续时间可调。）

| 字段 | 类型 | 默认值 | 备注 |
|---|---|---|---|
| `clampDurationSeconds` | float | 10.0 | 士气被固定在“动摇”的时长 |

### `ravenHost` — 亡者哀鸣

当一支渡鸦军团小队倒下时，同队幸存的渡鸦军团小队获得临时的近战攻击加成。之后再有小队倒下会刷新计时，但不会叠加加成。

| 字段 | 类型 | 默认值 | 备注 |
|---|---|---|---|
| `meleeAttackBonus` | int | 20 | 为幸存者提供的近战攻击 |
| `durationSeconds` | float | 20.0 | 加成的持续时间 |

### `sanguineCourt` — 无惧免疫

血色宫廷的小队会无视若干士气惩罚。这些是开/关的开关，而非数值——将某项设为 `false` 即可移除该免疫。

| 字段 | 类型 | 默认值 | 备注 |
|---|---|---|---|
| `immuneToFlankMorale` | bool | true | 免疫被侧翼包抄带来的士气惩罚 |
| `immuneToTerror` | bool | true | 免疫恐惧（来自造成恐惧的敌人） |
| `immuneToRetreatingAlliesMorale` | bool | true | 免疫附近友军撤退带来的士气惩罚 |

## `weather_overrides.json` - 天气效果与概率

每场战斗会从四种天气（晴天、雨天、雾天、雪天）中随机一种。此文件可以调整每种天气效果的**数值**，以及每个区域中各天气的**出现概率**。它不能添加新天气，也不能改变天气效果的类型：雨天总是减慢大型单位，雾天总是削弱远程单位，雪天总是降低士气。

每个块和每个字段都是可选的。不想修改的内容直接省略即可。

```json
{
    "rain": { "largeUnitSpeedModifier": "0.5", "removesChargeBonus": "false", "autoResolveAccuracyModifier": "0.5" },
    "snow": { "moralePenalty": "-15" },
    "fog":  { "accuracyModifier": "0.5", "rangeModifier": "0.75" },
    "regionWeathers": [
        {
            "race": "Gruntkin",
            "weathers": [
                { "weather": "ClearSkies", "likelihood": "40" },
                { "weather": "Rain",       "likelihood": "60" }
            ]
        }
    ]
}
```

倍率表示**保留的比例**，而不是减少的比例：`0.5` 表示减半，`0.75` 表示保留四分之三，`1` 表示关闭该效果。游戏内的天气提示会显示实时百分比，因此玩家看到的就是你修改后的数值。

### `rain` - 雨天

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `largeUnitSpeedModifier` | float | 0.5 | 雨天时大型单位的速度倍率；必须大于零 |
| `removesChargeBonus` | bool | true | 雨天时大型单位是否无法冲锋（无法冲刺，冲锋不会命中）；设为 `false` 则可正常冲锋 |
| `autoResolveAccuracyModifier` | float | 0.5 | 雨天时自动结算预测中所有小队的命中率倍率 |

### `snow` - 雪天

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `moralePenalty` | float | -10 | 加到每个小队的最大士气和当前士气上；负值降低士气，正值则会提高 |

### `fog` - 雾天

| 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `accuracyModifier` | float | 0.5 | 远程单位的命中率倍率 |
| `rangeModifier` | float | 0.5 | 远程单位的射程倍率（同时缩小驻军城门的射程弧线） |

### `regionWeathers` - 各区域概率

每个战役区域都属于一个种族，因此区域以该种族的名称作为键（种族名称与本指南其他部分相同：`IronLegion`、`Gruntkin`、`RavenHost`、`TaelindorForest`、`SanguineCourt`、`SakuraDynasty`、`DeepstoneHold`、`DrakosaurBrood`、`OlympianLeague`、`GreatMortality`、`ClockworkBarons`）。

一个条目会**替换该区域的整个天气表**，所以请列出你希望在该区域可能出现的所有天气。未列出的天气将不会再在该区域出现。概率值是相对权重而非百分比：`40` 和 `60` 表示 40% 和 60%，但 `2` 和 `3` 的含义完全相同。

| 字段 | 类型 | 说明 |
|---|---|---|
| `race` | string | 要替换哪个区域，以其所属种族表示 |
| `weathers[].weather` | string | `ClearSkies`、`Rain`、`Fog` 或 `Snow` |
| `weathers[].likelihood` | float | 相对权重，零或更大；整个列表的总和必须大于零 |

种族未知、天气未知或列表为空的条目会被跳过并记录警告，该区域保留原有概率。天气按战役种子逐节点随机生成，因此修改后的表在每次访问同一节点时仍会得到相同的天气。

## `event_mods.json` - 新的地图事件

为战役地图添加新的事件。它们会和游戏自带的事件一起参与抽取，使用相同的面板、骰子和奖励。每个事件写明它何时可以出现（幕、派系、英雄、出现概率）、最多十个选项（掷 d20、支付金币、献祭或离开），以及每种结果给出的奖励，奖励只能使用游戏自带的类型。事件文本写在你模组的 `localization_overrides.json` 中。

完整格式、所有选项类型和奖励类型、文本键名以及游戏的检查规则见单独的页面（英文）：[`docs/event-mods.md`](docs/event-mods.md)。[`ExampleMod/`](ExampleMod/) 添加了一个事件：迷途商队（The Lost Caravan）。

## 新的派系、单位与英雄

模组可以添加完整的新派系，带有自己的单位和英雄，也可以为游戏自带的派系添加新单位。每个新单位都以一个游戏自带的单位为副本开始，每个派系借用一个自带派系的外观，每个英雄借用一位自带英雄的头像和模型。名称、颜色、数值、被动、战役加成和英雄加成都由你来设定。

最多需要三个文件：`race_definitions.json`、`unit_definitions.json` 和 `hero_definitions.json`，文本写在 `localization_overrides.json` 中。所有字段、数量上限（共 4 个模组派系、256 个模组单位、每个派系 2 位英雄）、加载顺序与存档的规则，以及模组派系会出现在哪里，见单独的页面（英文）：[`docs/new-factions.md`](docs/new-factions.md)。[`ExampleRaceMod/`](ExampleRaceMod/) 添加了堡垒边境（The Bastion March），带有四个单位和两位英雄。

## `unit_visuals/` - 单位模型

模组可以替换单位在战斗、招募卡牌、声望界面和收藏馆中的外观。单位的属性和行为保持不变，只更换模型、动画、道具和卡牌图标。

单位模型无法手写。你需要在 Unity 中使用免费的烘焙工具 **TJBake** 制作：
[github.com/Memori-Studios/TJBake](https://github.com/Memori-Studios/TJBake)。它的说明文档会一步步教你烘焙角色。将输出目录指向你的模组：

```
Mods/
    MyModName/
        mod.json
        unit_visuals/
            HelmwallDefenders/    <- 单位名称，见上方的单位名称参考，拼写和大小写必须完全一致
                unit.json
                anim.bin
                anchors.bin
                body_0.mesh.bin
                ...
                icon.png          <- 可选，512x768，替换单位的卡牌图标
                rider/            <- 可选，为骑乘单位提供新的骑手
```

游戏会检查以下规则：

- **文件夹名就是单位名称。** 游戏不认识的名称会被跳过，并记录一条警告。如果是你的模组在 `unit_definitions.json` 中添加的单位，请使用它的键名（例如 `GateWardens`），并在 `unit.json` 中把 `unitName` 设为同一个键名。
- **火炮和驻军城门** 暂时不能更换模型。
- **会射击或施法的单位** 需要全部 15 个动画槽位。其他单位需要前 13 个。
- **弓与剑。** 大多数远程单位在近战时会收起弓、拔出剑。如果你替换的单位会这样做，每个变体都必须有 `bow` 道具和 `sword` 道具。如果它不会，变体就不能同时拥有两者。这样单位的战斗方式就与原来完全一致。
- **骑手。** 骑乘单位可以在 `rider/` 中提供新的骑手，也可以保留游戏原有的骑手。无论哪种方式，坐骑都需要一个 `saddle` 道具。游戏中本来没有骑手的单位不能添加骑手。
- **一到三个变体。** 部队会混用你提供的变体，不足三个时会重复使用。新的骑手也可以有自己的变体：它们会与坐骑的变体一一配对，任一方用完后会从头重复。

出现任何问题时，游戏会记录一条错误，指明文件夹、文件和违反的规则，该单位会继续使用原本的模型。大多数问题会在游戏启动时报告。弓与剑的规则在战斗加载时检查。

完整的文件格式以及模型必须遵守的规则见 [`docs/unit-json-schema.md`](docs/unit-json-schema.md) 和 [`docs/unit-visual-contract.md`](docs/unit-visual-contract.md)（英文）。

### 示例：Dude Bro

[`ExampleUnitMod/`](ExampleUnitMod/) 是一个完整的单位模型模组，你可以直接复制。它把征召剑士（Levy Swordsmen）变成 "Dude Bro"：一群赤手空拳的斗士，模型完全由代码生成（无需模型文件），包含三种外观、13 个动画、新的卡牌图标和新的名称。它的说明文档（英文）介绍了如何重新上色、改名以及制作你自己的模组；`source/` 文件夹里有生成它的脚本，以及一个可以检查你自己单位文件夹的检查工具。

## 测试你的模组

1. 按照上文所述，将你的模组文件夹放入 `Mods/` 目录中。
2. 启动游戏（如果游戏已在运行，请重启）。
3. 查看游戏内的 **模组** 菜单，确认你的模组已列出并已启用。
4. 进行一场战斗并确认改动是否生效——游戏会为每个已应用的覆盖文件记录一行日志（如果某处无法解析，也会发出警告），方便你在效果不符合预期时进行调试。

如果文件中存在拼写错误或无效值，游戏只会跳过该字段（若整个文件解析失败，则跳过整个文件），并记录一条警告，而不会崩溃——如果发现某些内容似乎没有生效，请检查日志。
