# 大体
    dubbo                     Spring
    starter--->containner--    ->ClassPathXmlApplicationContext--->beanFactory--->beans
# Question:
<h3>如何让bean 成为 远程调用</h3>

    Consumer:FactoryBean
                |
                |----ProviderBean--->methodA[remote]
                |----ConsumerBean--->methodB[local]
我第一反应：
   Consumer的FacotryBean中 做个 假的ProviderBean，所有方法的实现 全做成 远程调用。




