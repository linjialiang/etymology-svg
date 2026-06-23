# etymology-svg

500 个常用汉字字形演变 SVG 资源，通过 GitHub + jsdelivr CDN 为 H5 和微信小程序提供字形图片和演变数据。

## 文件结构

```
etymology-svg/
├── oracle/         # 甲骨文 SVG (222个)
├── bronze/         # 金文 SVG (306个)
├── seal/           # 小篆 SVG (452个)
├── clerical/       # 隶书 SVG (311个)
├── index.json      # 汉字索引（含演变数据、拼音、故事、覆盖率）
└── README.md
```

## 字形覆盖率

| 字体 | 可用 | 缺失 | 覆盖率 |
|------|------|------|--------|
| 甲骨文 (oracle) | 222 | 278 | 44% |
| 金文 (bronze) | 306 | 194 | 61% |
| 小篆 (seal) | 452 | 48 | 90% |
| 隶书 (clerical) | 311 | 189 | 62% |

缺失状态在 `index.json` 的每个 evolution 条目中通过 `sourceStatus: "missing"` 标记。

## index.json 数据结构

```json
{
  "version": "2.0.0",
  "total": 500,
  "evolutionStages": [...],  // 4个演变阶段定义（甲骨文→金文→小篆→隶书）
  "coverage": {...},          // 各字体覆盖率统计
  "entries": [
    {
      "char": "中",
      "pinyin": "zhōng",
      "category": "器物",
      "evolution": [
        {
          "stage": 1,
          "script": "oracle",
          "name": "甲骨文",
          "sourceStatus": "available",
          "sourceSvgPath": "oracle/中.svg"
        },
        {
          "stage": 2,
          "script": "bronze",
          "name": "金文",
          "sourceStatus": "missing"
        }
      ],
      "story": "字源演变故事...",
      "pictograph": { "objectName": "...", "caption": "..." }
    }
  ]
}
```

## CDN 使用

### jsdelivr CDN

```
https://cdn.jsdelivr.net/gh/linjialiang/etymology-svg@main/index.json
https://cdn.jsdelivr.net/gh/linjialiang/etymology-svg@main/oracle/中.svg
https://cdn.jsdelivr.net/gh/linjialiang/etymology-svg@main/seal/中.svg
```

## H5 使用示例

```html
<script>
const BASE = 'https://cdn.jsdelivr.net/gh/linjialiang/etymology-svg@main';

// 加载索引
const res = await fetch(`${BASE}/index.json`);
const data = await res.json();

// 按汉字查找演变数据
function getEvolution(char) {
  return data.entries.find(e => e.char === char);
}

// 显示某字体的 SVG
function showSvg(entry, script) {
  const evo = entry.evolution.find(e => e.script === script);
  if (!evo || evo.sourceStatus === 'missing') return null;
  return `${BASE}/${evo.sourceSvgPath}`;
}

const zhong = getEvolution('中');
const svgUrl = showSvg(zhong, 'oracle');
// => https://cdn.jsdelivr.net/gh/linjialiang/etymology-svg@main/oracle/中.svg
</script>
```

## 微信小程序使用示例

```javascript
const BASE = 'https://cdn.jsdelivr.net/gh/linjialiang/etymology-svg@main';

wx.request({
  url: `${BASE}/index.json`,
  success(res) {
    const data = res.data;
    const entry = data.entries.find(e => e.char === '中');

    // 获取可用的 SVG URL
    entry.evolution.forEach(evo => {
      if (evo.sourceStatus === 'available') {
        const url = `${BASE}/${evo.sourceSvgPath}`;
        // 加载并显示 SVG
      }
    });
  }
});
```

注意：微信小程序需要在管理后台将 `cdn.jsdelivr.net` 添加到 downloadFile 合法域名。

## 国内访问

jsdelivr CDN 在国内部分地区可能不稳定。备选方案：
1. 将 SVG 文件部署到腾讯云 COS / 阿里云 OSS
2. 使用自有服务器托管

`index.json` 中的 `sourceSvgPath` 为相对路径，替换 base URL 即可无缝切换。
