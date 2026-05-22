# 安装说明

## 1. GitHub 安装

克隆仓库：

```bash
git clone https://github.com/Kelin-wu/picturebook-story-illustrations.git
```

进入目录后确认包含这些文件：

```text
.codex-plugin/plugin.json
SKILL.md
agents/openai.yaml
instructions/
examples/
tests/
```

如果你的 Codex 环境支持本地插件，把整个仓库目录放到 Codex 可识别的插件目录中，再重启或刷新 Codex 插件列表。

## 2. Release 压缩包安装

也可以在 GitHub Releases 下载发布包：

```text
picturebook-story-illustrations-v2.3.0.zip
```

解压后，把完整目录放到 Codex 可识别的插件目录中。

## 3. 不支持插件的平台怎么用

如果你使用的平台不支持 `.codex-plugin/plugin.json`，可以按知识库方式使用：

1. 把 `SKILL.md` 作为主指令；
2. 把 `instructions/` 作为知识库或参考文件；
3. 把 `examples/` 作为示例输出；
4. 使用时发送：

```text
请用绘本故事与插图制作技能处理这份材料。
```

## 4. 商业使用

本项目允许个人学习和内部测试。

如果你要把本插件用于客户项目、商业交付、付费服务、课程产品、内容生产服务或团队商业流程，需要先获得作者的付费商业授权。

未获得授权时，不得：

- 将本插件用于商业项目；
- 将本插件转卖、改名发布或打包销售；
- 将本插件作为自己产品、平台或课程的一部分对外售卖；
- 基于本插件制作竞品服务。

商业授权请联系作者。
