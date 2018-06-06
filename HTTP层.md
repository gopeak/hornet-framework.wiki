### 控制器

控制器的功能是：
1. 获取请求的数据并进行校验和格式化
2. 流程控制
3. 统一的认证 权限控制
4. 调用逻辑或模型中的数据或方法，然后组装数据
5. 将数据提供给视图

每个控制器都应继承于基类BaseCtrl,BaseCtrl的定义了一些常用的页面跳转和通用函数,如
- 向视图传递数据 render();
- 重定向 redirect()
- 响应ajax请求的 success() 和 failed()
- 输出各种信息内容的 info() warn() error()

你可以根据当前项目需求重写并继承于 BaseCtrl ,加入如权限判断 公共加载等函数

注: 项目内的ajax请求代码放在控制器中而非 Api中

### 数据校验
可使用  github.com/Respect/Validation 
    
### 模型
与数据库 文件 缓存服务器操作的功能在此实现,BaseModel为模型基类，DbModel为数据库操作模型基类,  DbModel提供了数据库操作的封装
函数，详看 数据库操作章节
应为每一个表建立一个继承 DbModel 的模型,该模型需要根据当前表属性做以下定义：

```
<?php
namespace main\app\model;
 
class DemoModel extends DbModel{

    // 表前缀
    public $prefix = 'main_';
    
    // 表名称
    public $table = 'demo';

    // 默认获取字段
    public $fields = ' * ';
    
    // 表主键
    public $primary_key = 'id';

}
```

表模型只针对当前单表进行操作,连表或其他复杂的操作应该交由Logic层负责
表模型的db属性为 lib/MyPdo的实例,lib/MyPdo封装和简化了对PDO的操作

  
### 逻辑
逻辑层是项目的业务逻辑代码实现地方,逻辑层中的类可以 引用 model和其他资源,实现和组装好数据 返回给 控制器和Api层复用,
视图层可以直接引用和逻辑层中的属性和简单方法


### 视图
视图层是做数据输出，不做逻辑实现和流程跳转,视图层需要的数据只能由控制器提供或引用逻辑层的属性和简单方法

### Api

Api接口应该只是提供给项目外的系统使用,项目本身所调用的 ajax请求不写在此处

Api的功能是类似于控制器,不同在于认证机制和返回数据，主要功能和流程如下：

 1. 进行授权认证
 2. 获取请求的数据并进行校验和格式化
 3. 调用逻辑或模型中的数据或方法，然后组装数据
 4. 根据 protocol/Api 的实现,返回相应的数据格式给客户端

要创建一个Api接口,则 只需要在 service 下创建一个类及实现方法,方法的返回值即是返回的数据内容,
Api类应继承于BaseApi,根据不同的项目特点，你可以自定义和继承自己的BaseApi基类,

### 请求
通过统一通过函数  _GET(), _POST() , _REQUEST() 获取请求上来的数据
这些方法后面会做统一的过滤和安全处理

  
### 协议/响应
protocol下的IProtocol定义了响应数据的方法, api.php和ajax.php实现了具体的返回数据格式,

对于Api默认返回了如下json： 

```
     {
        "ret" :"",     // 返回状态标示符,如果不等于 '200' 则发生错误或异常
        "data":任意json格式,   // 返回业务数据,可以是任意基本类型
        "debug":{},    // debug调试数据
        "trace":[],    // 执行堆栈
        "time":1234343 // 响应时服务器时间戳
     }
```


      对于ajax默认返回

```
      {
        "ret":"",   // 如果不等于 '200' 则发生错误或异常
        "msg":"",
        "data":string | number | bool | [] | {} ,
      }
```

为提高 Api 返回数据的可靠性,Xphp 提供给了自动数据校验功能,只需要在具体的Api实现方法前 

加入@return_type doc注释,开发框架在数据响应前进行校验,校验数据属性是否缺失,类型是否一致,
 


  
### session
对于控制器页面的请求,Xphp才会启用session,而Api的请求则无需要session功能。
在 config/{app_status}/session.cfg.php 中可以对session一些属性进行设置。
为提高session的性能以及多服务器部署时共用session,可以在 php.ini 中配置session存储于 redis 或 memcached中


 