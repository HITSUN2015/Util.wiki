# AOP

## 基础信息
* 概念：(Aspect Oriented Programming)，也就是面向方面编程的技术
* 应用场景：
* * 持久化管理（Persistent）
* * 事务管理（Transaction Management）
* * 安全管理（Security）
* * 日志管理（Logging）
* * 调试管理（Debugging）

##Request调用流程

|调用顺序|范围|名称|配置文件|demo|
|-|-|-|-|-|
|1|serverlet|Filter|web.xml|[web]()
|2|spring|Interceptor|spring-web.xml|[spring-web.xml]()
|3|spring|Aop|spring-web.xml|[sring-web.xml]()

| 文件名称 | MAC | Linux ([All-16-5-21](http://192.168.0.160/linuxsoftware/linuxsoftware-16-5-21.tar.gz)) | Windows | memo |
| --- | --- | --- | --- | --- |
Elasticsearch-2.3.1||[tar.gz](http://192.168.0.160/linuxsoftware/elasticsearch-2.3.1.tar.gz)||[《权威指南》](http://es.xiaoleilu.com/010_Intro/05_What_is_it.html)
Firefox|[dmg](http://192.168.0.160/macsoftware/Firefox-latest.dmg)|||[官网](http://www.firefox.com.cn/)
Foxmail|[dmg](http://192.168.0.160/macsoftware/Foxmail_for_Mac_V1.2.0.dmg)|||[官网](http://www.foxmail.com/)
JDK7|[dmg](http://192.168.0.160/macsoftware/jdk-7u80-macosx-x64.dmg)|
JDK8|[dmg](http://192.168.0.160/macsoftware/jdk-8u60-macosx-x64.dmg)|[tar]
##Log日志功能实践
|需求|解决办法|缺陷
|-|
|log：Filter层的信息(eg:shiro)|在最外层写Filter记录日志|无法获取response信息
|log：返回值信息|LogInterceptor|尝试在spring中复写方法为成功
|log:返回值信息|LogAspect|成功spect|成功