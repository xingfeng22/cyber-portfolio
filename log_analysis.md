# Linux日志自动化分析脚本（Python）
## 1. 脚本原理
使用正则表达式匹配Nginx/Apache访问日志中的常见攻击特征（SQL注入/路径穿越/XSS等），提取攻击源IP并去重输出。
## 2. 运行环境
- 系统：Kali Linux
- 语言：Python 3
- 输入：`~/scripts/access.log`（模拟Web访问日志）
## 3. 执行步骤
1. 构造模拟日志文件，注入3条攻击特征请求
2. 运行： `python3 log_parser.py` 扫描日志
3. 输入：`~/scripts/log_parser.py`
![编写脚本](img/code_view.png)
4. 脚本提取匹配行的首列IP，去重后写入 `suspicious.txt`
![脚本执行](img/script_run.png)
![IP输出列表](img/output_list.png)
## 4. 实战价值
安全运营日常需处理海量日志，该脚本可嵌入Crontab定时运行，或对接SIEM告警流水线，实现攻击IP初筛自动化。