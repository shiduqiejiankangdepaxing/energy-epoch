# 图片与第三方资源署名

## 照片

网站「现场 / FIELD NOTES」「影像档案 / ARCHIVE」与尾声背景共使用 8 张真实照片/航拍，均来自 Wikimedia Commons。图片经过裁切、降饱和、压缩后以 base64 内嵌进单文件 HTML；未移除任何署名要求。

| 用途 | 原文件 | 作者 | 许可 | 原始页面 |
|---|---|---|---|---|
| 现场 · 煤 | Coal Haul Truck at North Antelope Rochelle | Peabody Energy, Inc. | CC BY 3.0 | https://commons.wikimedia.org/wiki/File:Coal_Haul_Truck_at_North_Antelope_Rochelle.png |
| 现场 · 电 | Platte Generating Station at Night – Coal Fired Power Plant in Nebraska | Tony Webster | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Platte_Generating_Station_at_Night_-_Coal_Fired_Power_Plant_in_Nebraska_(52894555609).jpg |
| 现场 · 网 | Transmission Lines at Sunset | Kkiefuik | CC BY 4.0 | https://commons.wikimedia.org/wiki/File:Transmission_Lines_at_Sunset.jpg |
| 现场 · 风 | Views of windmills and pasture land at sunset at Altamont Pass Wind Farm 01 | Levi Clancy | CC0 | https://commons.wikimedia.org/wiki/File:Views_of_windmills_and_pasture_land_at_sunset_at_Altamont_Pass_Wind_Farm_01.jpg |
| 尾声背景 | Wind farm at sunset | Always dreamin | CC0 | https://commons.wikimedia.org/wiki/File:Wind_farm_at_sunset.jpg |
| 档案 · 光 | Mead, Nebraska solar farm aerial 2026 | AllTheUsernamesAreInUse | CC0 | https://commons.wikimedia.org/wiki/File:Mead,_Nebraska_solar_farm_aerial_2026.jpg |
| 档案 · 运 | Coal Trains in Central Wyoming | Tony Webster | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:Coal_Trains_in_Central_Wyoming.jpg |
| 档案 · 水 | ThreeGorgesDam-China2009 | Le Grand Portage / Rehman | CC BY 2.0 | https://commons.wikimedia.org/wiki/File:ThreeGorgesDam-China2009.jpg |

CC BY 2.0 / 3.0 / 4.0 要求保留作者署名、许可标识与来源链接；CC0 图片本作品也主动署名。照片仅用于非商业性的校园科普作品展示；如商业使用，需重新核对许可。

## 第三方库

| 库 | 用途 | 许可 |
|---|---|---|
| Three.js r187 | WebGL 3D 煤标本 | MIT |
| GSAP 3.15 | 首屏入场时间轴 | GSAP Standard License（GreenSock） |
| esbuild | 构建内联 bundle | MIT |

这些库已通过 esbuild 打进 `index.html` 的内联 IIFE，运行时不需要 CDN。

## 数据

数据来源与口径见 `process/数据与来源.md`。网站中的数据均有页内注脚或来源说明。
