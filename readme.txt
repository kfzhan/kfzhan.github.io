传奇开服站 · 静态站点部署说明（小白版）
域名：https://kfzhan.github.io
=========================================

一、文件说明（全部平铺在根目录，不要建子文件夹）
  index.html          首页
  xinkai.html         今日新开服（完整开服表）
  danzhiye.html       单职业传奇
  heji.html           合击传奇
  fugu.html           复古传奇
  gonglue.html        攻略资讯列表
  *.html              31 篇文章页（文章名即文件名）
  about.html          关于本站（站长QQ、友链）
  404.html            404 页面
  sitemap.xml         网站地图（给百度/360 提交用）
  robots.txt          爬虫规则

二、上线到 GitHub Pages
  1. 注册/登录 GitHub，新建仓库，仓库名必须填：kfzhan.github.io
  2. 把本目录里的全部文件（不是压缩包）上传到仓库根目录
  3. 进入仓库 Settings → Pages → Source 选 Deploy from a branch
     Branch 选 main，目录选 / (root)，保存
  4. 等 1-3 分钟，访问 https://kfzhan.github.io 即可打开
  5. 以后更新：直接覆盖上传同名文件即可，URL 不要改

三、做 SEO 收录
  1. 百度搜索资源平台（ziyuan.baidu.com）添加站点 kfzhan.github.io，
     用“文件验证”方式：下载它给的 baidu_verify_xxx.html，原样放到根目录一起上传
  2. 验证通过后 → 普通收录 → sitemap → 提交 https://kfzhan.github.io/sitemap.xml
  3. 360 站长平台（zhanzhang.so.com）同样添加站点、验证、提交 sitemap
  4. 每天更新开服表（改 xinkai.html 和 index.html 里的时间/区服），
     百度对“持续更新”的站点抓取更勤

四、日常维护
  - 改标题/描述：打开对应 .html，改 <title>、description、keywords 三行
  - 加文章：复制任意一篇文章页改文件名和正文，再在 gonglue.html、
    index.html 里加一条链接，最后把新地址加进 sitemap.xml
  - 开服表：搜 "tt-row"，按同样格式复制一行改时间/区名/版本即可

五、注意事项
  - 本站为纯静态页面，不依赖数据库和后台，换服务器只需搬文件
  - 图片全部用 CSS 实现，没有外链，加载快、不易裂图
  - canonical、结构化数据、sitemap 已全部指向 https://kfzhan.github.io，
    如再换域名需全局替换（可用 VS Code 的“在文件中替换”）
  - 备案号 豫ICP备2024046820号 已放在页脚，如备案信息变更请同步修改