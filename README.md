# 小艾插件市场

只托管**清单**，不托管、不执行任何代码。

- `index.json`：市场索引，App 的「插件 › 插件市场」直接读这个文件
- `plugins/<id>/plugin.json`：每个插件自己的清单，App 点「获取」时下载安装

## 插件清单格式

```json
{
  "schema": 1,
  "id": "weather",
  "name": "天气",
  "version": "1.0.0",
  "description": "查天气",
  "author": "…",
  "homepage": "https://…",
  "baseUrl": "https://api.example.com",
  "headers": { "X-Api-Key": "…" },
  "actions": [
    {
      "name": "now",
      "label": "现在天气",
      "description": "查询某城市当前天气",
      "path": "/v1/weather?city={{city}}",
      "params": [ { "name": "city", "description": "城市名", "required": true } ]
    }
  ]
}
```

- `{{参数名}}` 在 path 里会被替换并做 URL 编码
- 只支持 GET；不支持本机 / 局域网地址（会被 NetGuard 拦掉）
- 一个 `actions` 条目 = 智能体里的一个工具（`plugin_<id>_<action>`）

## 加一个插件

1. 新建 `plugins/<id>/plugin.json`，按上面的格式写
2. 在 `index.json` 的 `plugins` 里加一条，`manifest` 指向 raw 链接
3. 提交到 `main`，App 里刷新市场即可看到

提交前建议手测：`curl "https://…/路径带上一次真实参数"` 能返回 200。
