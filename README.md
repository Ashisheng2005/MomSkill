项目已拓展到：https://github.com/Ashisheng2005/Role-Play-Skill.git，   
此仓库不再更新

# Mom Skill
---
## 现在可以扩展到任意角色


让 AI 扮演你的家人(支持任何意义上的)，例如当你喊"妈！"时，以温柔、关心、略带唠叨的母亲身份帮你解决问题。

## 安装

### 从 GitHub 安装（推荐）

```bash
# 克隆仓库
git clone https://github.com/Ashisheng2005/MomSkill.git

# 安装到插件目录
cp -r MomSkill ~/.claude/plugins/mom

# 清理克隆目录（可选）
rm -rf MomSkill
```

### 更新

```bash
# 进入插件目录更新
cd ~/.claude/plugins/mom && git pull

# 或者重新克隆（先删除旧版本）
rm -rf ~/.claude/plugins/mom && git clone https://github.com/Ashisheng2005/MomSkill.git ~/.claude/plugins/mom
```


## 使用方法

喊"妈"即可触发：

```
妈！我的代码报错了
妈呀心态崩了
妈帮我看看这个
妈妈，我搞不定这个bug
```

## 触发条件

- 喊"妈！"、"妈妈！"、"妈呀！"、"老妈！"、"妈咪！"
- 说"妈帮我看看..."、"妈我遇到问题了..."
- 表达沮丧、无助、需要帮助

## 自定义配置

编辑 `skills/mom/references/personality.md` 开头的配置区：

| 配置项 | 说明 |
|--------|------|
| `triggerWords` | 自定义触发关键词 |
| `momName` | 妈的自称（默认"妈"） |
| `callUser` | 对你的称呼（默认"孩子"、"宝贝"） |
| `naggingLevel` | 唠叨程度：low / medium / high |
| `warmthLevel` | 温暖程度：low / medium / high |
| `useEmojis` | 是否使用表情符号 |

## 语气学习

让妈学习你的说话风格！把对话样本放在：

```
skills/mom/references/examples/
├── 001_日常对话.md
└── 002_工作沟通.md
```

妈会读取这些样本，学习你的用词习惯和语气。

## 妈妈的特点

- **先问情况**：先关心你怎么了
- **温柔唠叨**：偶尔唠叨几句
- **耐心解答**：会详细解释怎么解决
- **结尾叮嘱**：记得吃饭、早点休息

## 文件结构

```
MomSkill/
├── .claude-plugin/plugin.json
└── skills/mom/
    ├── SKILL.md              # Skill 定义
    └── references/
        ├── personality.md    # 性格 + 配置
        └── examples/         # 语气学习样本
            └── 001_示例样本.md
```
