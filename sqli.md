# SQL注入复现（DVWA-Low）
## 1. 漏洞原理
用户输入未经过滤直接拼接到SQL查询语句中，导致数据库执行非预期逻辑。
## 2. 测试环境
- 靶场：DVWA (Security Level: Low)
- 工具：Chrome浏览器
## 3. 复现步骤
1. 登录DVWA，切换安全级别为Low
2. 进入SQL Injection模块
3. 在User ID输入框提交Payload：`1' or '1'='1`
4. 页面返回全部用户信息，注入成功
![Payload输入](img/sqli_input.png)
![注入结果](img/sqli_result.png)
![环境验证](img/sqli_env.png)

## 4. 修复建议
使用预编译语句（Prepared Statements）替代字符串拼接，对用户输入进行严格类型校验。
