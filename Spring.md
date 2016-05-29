<script src="mermaid.min.js"></script>
<script>mermaid.initialize({startOnLoad:true});</script>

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

Filter=>Interceptor=>AOP

1.

    <div class="mermaid">
        graph LR
            A-->B
            B-->C
            C-->A
            D-->C
    </div>
|fsdf|sdaf|
|----|----|
|fdsa|dsff|


|调用顺序|范围|名称|配置文件|demo|
|---|---|---|---|---|
|1|serverlet|Filter|web.xml|[web]()
|2|spring|Interceptor|spring-web.xml|[spring-web.xml]()
|3|spring|Aop|spring-web.xml|[sring-web.xml]()

##Log日志功能实践
|需求|解决办法|缺陷
|-|
|log：Filter层的信息(eg:shiro)|在最外层写Filter记录日志|无法获取response信息
|log：返回值信息|LogInterceptor|尝试在spring中复写方法为成功
|log:返回值信息|LogAspect|成功spect|成功