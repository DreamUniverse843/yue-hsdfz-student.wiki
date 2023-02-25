除非特别说明，所有 API 引用的 URL Root 前缀均为 https://yue.hsdfz.com.cn/oaklet/。

## 登录/退出登录

### 登录

URL Root: /j_spring_security_check

请求方法：POST

传递参数:

 - j_username - 对应考号
 - j_password - 对应密码(明文)
 - submit=%E7%99%BB%E3%80%80%E3%80%80%E5%BD%95 - 提交固定后缀

URL 构建示例：`https://yue.hsdfz.com.cn/oaklet/j_spring_security_check?j_username=用户名&j_password=密码&submit=%E7%99%BB%E3%80%80%E3%80%80%E5%BD%95`

响应：

 - 用户名或者密码有误时，在响应体 text 内返回 “用户名或密码错误！”。
 - 如果无误，则无错误提示并转入 /student/index.html。

特别提示：如果需要保持登录态需要存储 Cookies（建议使用 requests 库自带的 session 对象进行保持）

### 退出登录

URL Root：/j_spring_security_logout

请求方法：GET

传递参数：无

URL 构建示例：`https://yue.hsdfz.com.cn/oaklet/j_spring_security_logout`

响应：无

此操作后对应的 Cookies/Session 即失去登录态。