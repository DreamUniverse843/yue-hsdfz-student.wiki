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

## 考试数据获取

### 考试清单获取(相当于和网页查询一致)

URL Root：/student/listprojectwithlinkhtmldata.html

请求方法：GET

传递参数：uid - 对应考号

URL 构建示例：`https://yue.hsdfz.com.cn/oaklet/student/listprojectwithlinkhtmldata.html?uid=用户名`

响应：形如下列格式的考试 id 数据，通常情况下一次响应会包含多个考试

```
<li class="jstree-closed" id="666" itemprop="project">
                <!--
                <a href="getexamgrademultitotalofuser.html?projectid=666&uid=用户名">我是一个考试(已完成)</a>
                -->
                我是一个考试(已完成)
</li>
```

此操作可取得当前可见的所有考试(和网页端查询结果无异)。

### 考试学科获取(网页端无显示时使用此方法直查)

URL Root：/student/listvalidsubjecthtmldata.html

请求方法：GET

传递参数：pid - 对应考试编号

URL 构建示例：`https://yue.hsdfz.com.cn/oaklet/student/listvalidsubjecthtmldata.html?pid=666`

响应：形如下列格式的考试学科数据，通常一次考试会包含多个学科

```
<li class="jstree-closed" itemid="14" itemprop="subject" itemref="108">语文</li>
```

此操作可取得对应考试编号相关的考试科目，且可以无视 `/student/listprojectwithlinkhtmldata.html` 无法获取考试数据的情况。