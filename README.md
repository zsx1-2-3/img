# img

个人图床仓库（公开），按项目分目录存放文章配图。图片均为原创截图，可自由引用。

| 目录 | 用途 |
|---|---|
| `hw3/` | 第三次作业：Python 爬虫（图片抓取 / 股票行情 / 外汇牌价）博客配图，7 张 |

## 直链格式

```
raw       https://raw.githubusercontent.com/zsx1-2-3/img/main/<目录>/<文件名>
jsDelivr  https://cdn.jsdelivr.net/gh/zsx1-2-3/img@main/<目录>/<文件名>
```

两条链路指向同一份文件，按访问环境二选一：

- `raw.githubusercontent.com` —— GitHub 官方，无缓存延迟，部分网络环境可能被干扰；
- `cdn.jsdelivr.net` —— Cloudflare CDN，国内时有波动，但有缓存、加载快。

jsDelivr 缓存 7 天，**替换同名图片后**需要手动刷新：

```
https://purge.jsdelivr.net/gh/zsx1-2-3/img@main/hw3/01_single_thread.png
```

## hw3

| 文件 | 内容 |
|---|---|
| `01_single_thread.png` | 作业① 单线程爬虫运行日志 |
| `02_multithread.png` | 作业① 多线程爬虫运行日志 |
| `03_images_wall.png` | 作业① 下载的 149 张图片 |
| `04_stock_terminal.png` | 作业② 股票爬虫控制台输出 |
| `05_stock_mysql.png` | 作业② MySQL 数据表 |
| `06_forex_terminal.png` | 作业③ 外汇爬虫控制台输出 |
| `07_forex_mysql.png` | 作业③ MySQL 数据表 |
