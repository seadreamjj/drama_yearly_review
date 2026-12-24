# 广播剧年终数据盘点

本项目用于自动采集和整理猫耳 FM、漫播平台的广播剧年度数据，通过 GitHub Actions 定时执行数据采集脚本，生成年度盘点数据文件。

## 一、项目功能

项目包含两个独立的数据采集脚本：

- **猫耳数据采集**：通过 `fetch_maoer.py` 获取猫耳平台相关广播剧数据。
- **漫播数据采集**：通过 `fetch_manbo.py` 获取漫播平台相关广播剧数据。

两个脚本依次执行，读取 `data/` 文件夹中的 Excel 文件，并将统计结果保存至 `output/` 文件夹。

## 二、项目目录

```text
year-end-review/
│
├── .github/
│   └── workflows/
│       └── yearly-review.yml
│
├── data/
│   ├── maoer.xlsx
│   └── manbo.xlsx
│
├── output/
│
├── fetch_maoer.py
├── fetch_manbo.py
├── requirements.txt
└── README.md
```

### 文件说明

| 文件或目录 | 用途 |
|---|---|
| `fetch_maoer.py` | 猫耳数据采集脚本 |
| `fetch_manbo.py` | 漫播数据采集脚本 |
| `data/` | 存放两个平台对应的 Excel 数据源 |
| `output/` | 保存年终盘点生成的数据文件 |
| `requirements.txt` | Python 依赖配置 |
| `yearly-review.yml` | GitHub Actions 自动运行配置 |

## 三、自动运行

本项目使用 GitHub Actions 执行定时任务。

**计划运行时间：**

北京时间每年 1 月 1 日 00:00。

对应 UTC 时间为每年 12 月 31 日 16:00。

自动执行顺序：

1. 检出 GitHub 仓库代码。
2. 配置 Python 运行环境。
3. 安装所需依赖。
4. 执行 `fetch_maoer.py`。
5. 执行 `fetch_manbo.py`。
6. 将生成的文件保存至 `output/`。
7. 将更新后的输出文件提交回 GitHub 仓库。

## 四、手动运行

支持通过 GitHub Actions 手动启动：

1. 进入仓库的 Actions 页面。
2. 选择「年终盘点」工作流。
3. 点击 `Run workflow`。
4. 等待两个平台的数据采集完成。

可以在正式运行前手动测试，检查数据读取、接口请求和文件输出是否正常。

## 五、运行环境

- Python 3.12
- GitHub Actions
- 依赖库见 `requirements.txt`

如脚本需要平台 Cookie，应通过 GitHub Repository Secrets 配置，不要将 Cookie 直接写入代码或公开提交。

## 六、数据保存

所有采集结果统一保存在 `output/` 文件夹。

建议按照平台和统计日期区分文件，保留猫耳与漫播的年度盘点结果，避免重复运行时覆盖已有数据。

---

**项目用途：** 广播剧年度数据采集与盘点。

**运行平台：** GitHub Actions。
