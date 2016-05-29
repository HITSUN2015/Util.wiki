#AOP
(Aspect Oriented Programming)，也就是面向方面编程的技术

#关于切面编程
##Web Server端Request 流畅介绍
|调用顺序|范围|名称|配置文件|demo|
|-|
|1|serverlet|Filter|web.xml|[web]()
|2|spring|Interceptor|spring-web.xml|[spring-web.xml]()
|3|spring|Aop|spring-web.xml|[sring-web.xml]()

##Log日志功能实践
|需求|解决办法|缺陷
|-|
|log：Filter层的信息(eg:shiro)|在最外层写Filter记录日志|无法获取response信息
|log：返回值信息|LogInterceptor|尝试在spring中复写方法为成功
|log:返回值信息|LogAspect|成功spect|成功