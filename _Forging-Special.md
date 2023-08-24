## Conventions

**Blueprint Configuration**: The yml file in the forging blueprint file configuration directory. This article uses `Forging Master's Sword.yml` as an example.


## Command Introduction

The command to open the forging interface in the game
```
/nwe dz
```

## File Path

Forging blueprint file configuration directory `./plugins/NWeapon/ForgeBlueprint`

> Forging Master's Sword.yml
```yaml
类型: Blueprint
外形:
- minecraft:book
- 0.0
附魔: []
名字: §r§bForging Master's Sword Forging Blueprint
介绍: |-
  §r§5Required materials:
  §r§3[§5Purity 1 Primordial Stone§3]§r *1
  §r§bFirst-order Forging Material§r *5
  §r§aLower-level Equipment Core§r *1
  §r§fIron Ingot§r *3
  §r§fCoal§r *10
消耗: false
限制等级: 0.0
方案:
- - mi@1:Purity 1 Primordial Stone
  - mi@5:First-order Forging Material
  - mi@1:Lower-level Equipment Core
  - item@265:0:3
  - item@263:0:10
- - nweapon@weapon:Forging Master's Sword
获得经验: 1.0
```

The main configuration for the forging part is in `./plugins/NWeapon/Config.yml`

> Config.yml
```yaml
锻造模式: 1.0
锻造词条: true
锻造:
- - §3Truth
  - §4Defying Heaven
  - §6Legend
  - §5Epic
  - §9Rare
  - §bFine
  - §aExcellent
  - §7Common
  - §1Rough
- - 0.005
  - 0.025
  - 0.03
  - 0.05
  - 0.14
  - 0.175
  - 0.2
  - 0.275
  - 0.1
- - 3-2.75
  - 2.75-2.45
  - 2.45-2
  - 2-1.65
  - 1.65-1.4
  - 1.4-1.15
  - 1.15-1
  - 1-0.9
  - 0.9-0.8

```

## Forging Mode

The impact on the requirements.

### 0, Original equipment plus materials

When the forging mode is `0`, we require the player to put the original equipment (that is, the `nweapon@weapon:Forging Master's Sword` part of the forging configuration) and the material requirements in the **first slot** of the forging interface.

### 1, Materials only

When the forging mode is `1`, only materials are required.

## Forging Entry

The impact on the attribute addition mechanism.

### Enable and configure

#### Step 1

To enrich the fun and playability, NWeapon provides forging entry, which needs to be enabled in the configuration `./plugins/NWeapon/Config.yml`
```yaml 
锻造词条: true 
```

#### Step 2

You also need to make additional configurations for the entry probability, bonus, and attributes in the `./plugins/NWeapon/ForgeEntry.yml` file.

```yaml 
Config: # Main configuration, do not delete 
  maxLevel: 15 # This affects the number of times the entry is enhanced when the enhancement model is set to2 
  ubEntry:
  defaultCount: # The default number of subentries 
    list:
    - 2
    - 3
    - 4
    p:
    - 0.5
    - 0.35
    - 0.15
  Update: 3 # Update subentries every3 levels (number, upgrade attributes) 
  MaxCount: 4 # Up to4 subentries 
  updateAddCount: true # Each time you upgrade a subentry, you will try to add a subentry number, up to MaxCount 
mainHand: # key 
  mainEntry: # Main entry 
    list:
    - 攻击力
    - PVP攻击加成
    - PVE攻击加成
    p:
    - 0.4
    - 0.3
    - 0.3
  ubEntry: # Subentry 
    list:
    - 攻击力
    - 防御力
    - 生命加成
    - 攻击加成
    - 防御加成
    - 生命恢复
    - 每秒恢复
    - 暴击率
    - 暴击倍率
    p:
    - 0.1579
    - 0.1579
    - 0.1053
    - 0.1053
    - 0.1053
    - 0.1053
    - 0.1053
    - 0.0789
    - 0.0789
```

`list` is the entry list.

`p` is the probability list, indicating the probability of the corresponding entry. The sum of the `p` list is `1`.