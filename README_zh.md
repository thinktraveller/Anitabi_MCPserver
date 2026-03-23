# Anitabi MCP Server

[English](README.md) | 中文

这是一个 MCP (Model Context Protocol) 服务器，提供搜索动画（Bangumi）并查找其对应的“圣地巡礼”地点的工具。本服务器使用了 [Bangumi API](https://bgm.tv/) 和 [Anitabi API](https://anitabi.cn/)。

## 功能列表

本服务器提供以下工具：

- `search_bangumi`: 通过名称搜索动画，获取其 Bangumi ID。
- `get_anime_lite_info`: 通过 Bangumi ID 获取特定动画的圣地巡礼精简信息（包括前 10 个标志性地点）。
- `get_anime_detail_points`: 通过 Bangumi ID 获取特定动画的详细圣地巡礼地点信息。
- `get_map_url`: 获取在浏览器中查看动画圣地巡礼地图的 URL。*（注：由于接口问题，此功能暂时无法正常使用）*

## 安装

```bash
# 可选：使用 uv 安装
uv tool install anitabi-mcpserver
```

## 配置

将以下内容添加到您的 MCP 客户端配置中（例如 Claude Desktop）：

```json
{
  "mcpServers": {
    "anitabi-mcpserver": {
      "command": "uvx",
      "args": [
        "--refresh",
        "anitabi-mcpserver"
      ]
    }
  }
}
```

## 开发

1. 克隆此仓库。
2. 运行 `uv build` 构建包。
3. 运行 `uv run anitabi-mcpserver` 在本地测试。

## 致谢

特别感谢以下项目提供的 API 支持，使得本工具的实现成为可能：
- [Bangumi API](https://github.com/bangumi/api)
- [Anitabi.cn API](https://github.com/anitabi/anitabi.cn-document)

## 协议

本项目采用 **AGPL-3.0 License with Commercial Restriction** 协议进行开源。
详情请参阅 [LICENSE](LICENSE) 文件。
