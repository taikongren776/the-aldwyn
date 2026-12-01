# The Aldwyn · 奥尔德温河

一艘插着黄旗的纸船从棉草下的泉眼出发，沿虚构的英国河流奥尔德温河漂行 138 公里。向下滚动，画面便向右展开。从荒原、驮马桥和老磨坊，到潮汐泥滩与暮色灯塔，十一站共用一条连续的 SVG 河道。

![霍布沼地泉眼。黄旗纸船停在细流上，岸边有棉草和一只杓鹬，下方河图标出了全程站点。](docs/aldwyn-spring.png)

## 本地打开

下载或克隆仓库后，用浏览器打开 `dist/index.html` 即可离线游览。项目使用原生 HTML、CSS、JavaScript 和内联 SVG，无需安装依赖或构建。

如果想通过本地服务器预览，可以在仓库根目录运行以下命令，再打开 [本地预览](http://localhost:8000/)。

```sh
python -m http.server 8000 --directory dist
```

## 怎样沿河前行

| 操作 | 效果 |
| --- | --- |
| 滚轮、触控板、上下或左右滑动 | 顺流或逆流行进 |
| 鼠标拖动景观 | 推动全景，松开后短暂滑行 |
| 方向键、Page Up / Page Down、空格 / Shift + 空格 | 微调位置或分段前进、后退 |
| Home / End | 前往泉眼或大海 |
| 点击底部微缩河图或打开 Journey index | 前往指定位置或站点 |
| 点击扬声器按钮 | 开关合成河声，初始静音 |

在 **80 公里的船闸**前放慢滚动，可以看到窄船“耐心号”随水位升高、向上游驶出，然后轮到纸船进入闸室。向回滚动可以倒看整个过程。系统开启“减少动态效果”时，页面改为逐站浏览，并停用视差和水面动画。

## 沿途十一站

| 公里 | 站点 | 看点 |
| ---: | --- | --- |
| 0 | Hob Moor Spring · 霍布沼地泉眼 | 棉草、杓鹬与纸船下水处 |
| 6 | Grey Mare Steps · 灰母马阶 | 粗砂岩阶上的第一道瀑布 |
| 17 | Packhorse Bridge · 驮马桥 | 单孔石桥下的河乌 |
| 31 | Farrow Mill · 法罗磨坊 | 支流 Farrow Beck 与转动的水轮 |
| 48 | The Water Meadows · 水草甸 | 浅水中的牛和苍鹭，海拔 71 米，流量 9 m³/s |
| 63 | Aldwynbridge · 奥尔德温布里奇镇 | 啤酒厂、堰、垂钓者与八人赛艇 |
| 80 | Patience Lock · 耐心号船闸 | 随滚动升降的水位与窄船 |
| 97 | The Intake · 水库取水口 | 输电塔、架空线与杨树 |
| 115 | The Tidal Limit · 潮汐界限 | 泥滩、倾斜停泊的船与涉禽 |
| 131 | The Docks · 码头 | 起重机、挖泥船与渡轮 |
| 138 | The Open Sea · 开阔海 | 沙洲、灯塔与落日的倒影 |

河名、地点、海拔和流量均为本作品的虚构设定。

## 项目结构

| 文件 | 用途 |
| --- | --- |
| [dist/index.html](dist/index.html) | 舞台、站点说明、旅程索引与底部导航 |
| [dist/art.js](dist/art.js) | 河岸几何、地形排线、动植物与站点插画 |
| [dist/journey.js](dist/journey.js) | 行进输入、视差、纸船与船闸动作、读数和合成音效 |
| [dist/style.css](dist/style.css) | 字体排印、响应式布局、纹理与动画 |
| [.openai/hosting.json](.openai/hosting.json) | Sites 静态托管配置 |

修改插画时编辑 `dist/art.js`，调整站点文案或水文读数时编辑 `dist/journey.js`。保存后刷新页面即可预览。
