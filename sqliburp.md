# SQL注入复现（DVWA-Low）
## 原理
用户输入未过滤直接拼入SQL语句，导致逻辑绕过。
## 工具
Burp Suite Community
## 步骤
1. 开启代理拦截
2. 构造Payload: `1' or 1=1 -- `
3. 捕获请求并验证回显
## 修复
使用预编译语句（Parameterized Query），禁止字符串拼接。
![Payload输入](img/input.png)
![Burp请求包](img/burp_req.png)
![返回用户列表](img/result.png)