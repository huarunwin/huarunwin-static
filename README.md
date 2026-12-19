# 华润赢公开静态内容镜像

本仓库保存 [华润赢网站](https://huarun.win/) 成功部署后的公开 HTML 与静态资源，供 [华润赢客户端](https://github.com/huarunwin/huarunwin) 读取。

网站发布流程在 Cloudflare 上传及数据确认成功后，将同一次构建的公开文件同步至本仓库 main。内容未变时不新增提交；失败时保留上一份镜像，因此镜像仍可能暂时晚于网站。GitHub Pages 保持关闭。

根页面对应 index.html，其他页面按原路径追加 .html。图片与其他公开资源保持原路径。客户端使用 https://raw.githubusercontent.com/huarunwin/huarunwin-static/main/ 读取文件，按原网站 URL 解析链接。镜像排除后台页面、独立的 .rsc 文件、源码映射、Worker、构建报告和凭据。购买、下载、纠错及其他在线交互使用原网站或第三方入口。

镜像包含本次构建的脚本、样式、机场和 VPS 筛选索引及动态分页数据。原站为缓存的旧页面保留对应资源十四天。明信片使用 WebP 展示模板，不重复收录对应的两份制作原图。

feed-data.json 是动态数据入口。按公开页面路径查找分类分页、人物列表或原文分片，在同一个 Git 提交中读取文件并校验文件名中的 SHA-256。正文是原始文本，不要直接当作 HTML。

airport-purchases.json 保存本次发布的机场购买路径及对应的最终公开地址，供 huarunwin.github.io 生成直达链接。

VPS 套餐和动态详情页沿用原有 .html 路径，正文、价格和链接可直接读取。阅读站构建时按 SHA-256 从同一提交的 _reader/shell/ 恢复共享导航和页脚，无需客户端请求这些片段。其他交互页仅无损压缩可识别的连续 RSC 数据。应用版本页保留普通 HTML 的全部版本与附件信息。

公开内容与第三方图片、脚本仍遵循原站声明及各自许可，本镜像不授予额外权利。价格、版本与可用性请以原站为准；内容纠错使用 [原站纠错入口](https://huarun.win/corrections)。
