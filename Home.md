Welcome to the TP-Admin-V2.0 wiki!
# TP-Admin #
系统以Thinkphp为底层框架，融合PHPCMS思想进行开发建立的一个大型的系统后台；以模块化开发方式做为功能开发形式；框架易于功能扩展，代码维护，优秀的二次开发能力，可满足所有网站的应用需求。

# 主要功能介绍 #
## 全新框架
采用全球认可的最为先进的开放理念——OOP（面向对象），进行全新框架设计。框架结构更为清晰，代码更易于维护。模块化做为功能的开发形式，让扩展性得到保证。采用国内最流行的MVC框架Thinkphp作为底层开发框架，让二次开发变得更为简单。同时引入composer、命名空间支持和模块化的完善，为大型应用和模块化开发提供了更多的便利。

## 功能模块化
目前已提供PHPCMS所具有的内容模型，在此基础上扩展出通用模型结合菜单管理，让后台变得更加完善灵活，你可以随意定制你想要的任何内容，只需要简单的后台操作，就能定制出你想要的内容。 已有模块：栏目，菜单，联动菜单，系统日志，附件上传，多站点RBAC权限管理等

## 站群系统
TP-Admin率先把只有大型门户才可使用的站群系统引入到以Thinkphp为底层的开源系统中。各个站点权限互相独立、操作互不影响。

## 强大的模型机制
TP-Admin 拥有超强的自定义模型和字段功能；把系统灵活度发挥到了极致，可以不用编程就实现各种信息发布和检索。系统不仅内置了PHPCMS的核心内容模型，还扩展了通用模型，较内容模型更为灵活方便，结合特质的菜单机制可以随心所有的扩展出你想要的后台界面，任意的内容模型。

# 演示站点 #
[在线演示站点](http://tp-admin.hhailuo.com/)
用户名: tp-admin 密码: tp-admin

# 安装 #
* 下载最新版本TP-Admin
* 创建数据库并导入Docs/tp-admin.sql。
* 修改数据库配置参数APP/Common/Conf/database.php(线上配置)，或者添加本地配置文件APP/Common/Conf/local.php(本地参数)。local将覆盖database的配置
* 配置Apache:DocumentRoot(Nginx: root) 到 /Public/ 系统入口文件/Public/index.php
* 开启重写

  [ Apache ]

  * httpd.conf配置文件中加载了mod_rewrite.so模块;
  * AllowOverride None 将None改为 All;
  * 把下面的内容保存为.htaccess文件放到应用入口文件的同级目录下;

    `<IfModule mod_rewrite.c>
        RewriteEngine on
        RewriteCond %{REQUEST_FILENAME} !-d
        RewriteCond %{REQUEST_FILENAME} !-f
        RewriteRule ^(.*)$ index.php/ [QSA,PT,L]
    </IfModule>`

   [ Nginx ]
   
   在Nginx低版本中，是不支持PATHINFO的，但是可以通过在Nginx.conf中配置转发规则实现：
    
    `location / { // …..省略部分代码
        if (!-e $request_filename) {
            rewrite  ^(.*)$  /index.php?s=  last;
            break;
         }
    }`
   
* 安装成功，登陆后台。 默认用户名密码为 admin / admin。


# 问题反馈 #
Have a bug or an issue with this system? Open a  [ here on ](https://github.com/476552238li/TP-Admin-V2.0/issues)  GitHub。

# Creator #
TP-Admin 是由 [李志亮](http://www.hhailuo.com) 创建和维护。鼓励代码共享但请尊重[原作者](http://www.hhailuo.com)的著作权



##目录
* 我的面板
    * 个人信息
        * 默认首页
        * 密码修改
             * 异步检测emial合法性
             * 异步检测密码
             * 异步检测用户名
    * 快捷操作
        * 缓存清理
* 设置
    * 相关设置
        * 站点管理
             * 添加
             * 修改
             * 站点目录重名检测
             * 站点名称重复检测
             * 删除
             * 站点切换
    * 管理员设置
        * 角色管理
             * 编辑
             * 授权
             * 删除
             * 添加
        * 管理员管理
             * 添加
             * 编辑
             * 删除内容
    * 内容发布管理
        * 内容管理
             * 修改
             * 添加
             * 联动菜单字段载入
             * 快速进入异步搜索
             * 标题重复检测
             * 显示相关文章
             * 相关文章
             * 异步加载栏目
             * 内容管理首页
             * 删除
             * 侧边栏
             * 发布到其他栏目
        * 栏目管理
             * ajax检查栏目是否存在
             * 排序
             * 删除
             * 修改
             * 添加
        * 模型管理
             * 模型字段管理
                 * 添加字段
                 * 修改字段
                 * 字段属性异步载入
                 * 字段重复检查
                 * 字段排序
                 * 禁用字段
                 * 删除字段
             * 模型名称重复异步检测
             * 删除
             * 编辑
             * 添加
             * 模型预览
        * 附件管理
             * 图库
    * 推荐位管理
        * 推荐位
             * 添加
             * 修改
             * 删除
             * 添加推荐位模型异步加载
             * 添加推荐位栏目异步加载
             * 删除推荐位文章
             * 推荐位文章排序
             * 排序
             * 推荐位文章列表
* 扩展
    * 扩展管理
        * 菜单管理
             * 添加
             * 编辑
             * 删除
             * 排序
        * 操作日志
             * 查询
        * 联动菜单
             * 删除子菜单
             * 排序
             * 编辑
             * 显示子菜单
             * 删除顶级菜单
             * 添加顶级菜单
             * 添加子菜单
* 通用模型
    * 内容管理
        * 内容管理