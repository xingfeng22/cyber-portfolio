# XSS(Stored) + CSRF 复现（DVWA-Low）
## 1. 漏洞原理
- 存储型XSS：恶意脚本被存入数据库，其他用户访问时自动执行
- CSRF：诱导已登录用户点击恶意链接，利用其Cookie权限伪造请求
## 2. 测试环境
- 靶场：DVWA (Security Level: Low)
- 工具：Chrome浏览器
## 3. 复现步骤
### 存储型XSS
1. 进入XSS(Stored)模块
2. Name字段提交：`<script>alert('stored_xss')</script>`
3. 页面加载时自动执行JS弹窗
![Name输入](img/xss_name.png)
![弹窗执行](img/xss_alert.png)
### CSRF
1. 进入CSRF模块
2. 修改密码为test123456并提交
3. 浏览器地址栏显示完整GET参数请求，密码被伪造修改
![修改成功带参数](img/csrf_success.png)
## 4. 修复建议
- XSS：对用户输入进行HTML实体编码，部署CSP策略
- CSRF：请求添加Anti-CSRF Token，校验Referer/Origin头