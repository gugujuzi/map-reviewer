# 🗺️ Map Reviewer - 地图合规审核工具

基于《公开地图内容表示规范》等法规，对地图图片进行自动化合规审核。

## 功能

- 上传地图图片，自动审核 17 项合规要点
- 输出结构化审核报告（通过/不通过/待确认）
- 不通过项给出修改建议和法律依据
- 拿不准的项指路到联系人协助

## 适用场景

- 检查地图设计稿是否符合规范
- 审核产品中使用的地图素材
- 公司内部地图合规审查流程

## 安装

### 方式一：直接安装到 SmartWork

```bash
# 克隆或下载本项目
cd map-reviewer-github

# 安装到 SmartWork skills 目录
cp -r . ~/.SmartWork/skills/map-reviewer
```

### 方式二：解压安装

```bash
unzip map-reviewer-github.zip -d ~/.SmartWork/skills/
```

## 使用

在 SmartWork 中：

1. 上传地图图片
2. 说"帮我审核这张地图"

或使用默认提示词：
> 帮我审核这张地图是否符合中国地图表示规范

## 审核项目（17 项）

| 类别 | 要点 |
|------|------|
| 领土范围与国界 | 中国领土范围、国界线画法、南海断续线、重要岛屿 |
| 南海诸岛 | 四至范围、岛礁表示、国名标注、海南省地图 |
| 钓鱼岛 | 钓鱼岛及其附属岛屿 |
| 台湾省 | 台湾省表示规范 |
| 特别行政区 | 香港澳门 |
| 行政区划 | 县级以上行政区域界线 |
| 争议地区 | 克什米尔地区 |
| 地名标注 | 地名规范（含8处历史名称括注） |
| 涉密信息 | 禁止公开内容检查 |
| 精度与影像 | 地图精度规范 |

## 法律依据

- [《公开地图内容表示规范》](https://www.gov.cn/gongbao/content/2023/content_5752310.htm)
- [《中华人民共和国测绘法》](https://www.gov.cn/gongbao/content/2002/content_61745.htm)
- [《地图管理条例》](https://www.gov.cn/c16761/2015-12/14/content_5023591.htm)

## 自定义配置

修改 `SKILL.md` 中的联系人：
```markdown
## 注意事项
- 联系人：XXX（地图审核 · 国界线与法规合规）
```

## 项目结构

```
map-reviewer/
├── SKILL.md              # 技能主文件
├── agents/
│   └── openai.yaml      # UI 配置
├── references/
│   └── checklist.md     # 17 项审核清单
├── README.md           # 本文件
└── LICENSE           # MIT 协议
```

## 开源协议

MIT License - 欢迎贡献和改进！

## 问题反馈

如有问题或建议，请提交 Issue。
