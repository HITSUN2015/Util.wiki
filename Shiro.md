
配置文件

web.xml
    <filter>
        <filter-name>shiroFilter</filter-name>
        <filter-class>org.springframework.web.filter.DelegatingFilterProxy</filter-class>
        <init-param>
            <param-name>targetFilterLifecycle</param-name>
            <param-value>true</param-value>
        </init-param>
    </filter>
    <filter-mapping>
        <filter-name>shiroFilter</filter-name>
        <url-pattern>/*</url-pattern>
    </filter-mapping>

spring-shiro.xml


<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xmlns:util="http://www.springframework.org/schema/util"
       xsi:schemaLocation="
          http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
          http://www.springframework.org/schema/util http://www.springframework.org/schema/util/spring-util.xsd">
    <bean id="userRealm" class="cn.egenie.web.common.shiro.UserRealm"/>
    <bean id="securityManager" class="org.apache.shiro.web.mgt.DefaultWebSecurityManager">
        <!-- Single realm app.  If you have multiple realms, use the 'realms' property instead. -->
        <property name="realm" ref="userRealm"/>
    </bean>
    <!-- filter -->
    <!--替换默认的form 验证过滤器-->
    <bean id="formAuthenticationFilter" class="cn.egenie.web.common.shiro.CustomFormAuthenticationFilter">
        <property name="defaultSuccessUrl" value="/main"/>
        <property name="adminDefaultSuccessUrl" value="/main"/>
        <!--表单上的用户名/密码 下次自动登录的参数名-->
        <property name="usernameParam" value="username"/>
        <property name="passwordParam" value="password"/>
        <property name="smsCodeParam" value="smsCode"/>
        <property name="rememberMeParam" value="rememberMe"/>
    </bean>
    <!--静默登录的验证器-->
    <bean id="muteAuthenticationFilter" class="cn.egenie.web.common.shiro.NonFormAuthenticationFilter">
        <property name="successUrl" value="/oms/orders"/>
        <property name="loginUrl" value="/api/tenant/integrate/login"/>
        <!--表单上的用户名/密码-->
        <property name="usernameParam" value="userID"/>
        <property name="passwordParam" value="token"/>
    </bean>
    <!--PDA登录专用Filter-->
    <bean id="pdaAuthenticationFilter" class="cn.egenie.web.common.shiro.CustomFormAuthenticationFilter">
        <property name="defaultSuccessUrl" value="/main"/>
        <property name="adminDefaultSuccessUrl" value="/main"/>
        <!--表单上的用户名/密码 下次自动登录的参数名-->
        <property name="usernameParam" value="username"/>
        <property name="passwordParam" value="password"/>
        <!--<property name="deviceIDParam" value="deviceID"/>暂时不使用-->
    </bean>

    <!-- 退出登录过滤器 -->
    <bean id="logoutFilter" class="cn.egenie.web.common.shiro.CustomLogoutFilter">
        <property name="redirectUrl" value="/shiro_login"/>
    </bean>

    <bean id="shiroFilter" class="org.apache.shiro.spring.web.ShiroFilterFactoryBean">
        <property name="securityManager" ref="securityManager"/>
        <!-- override these for application-specific URLs if you like:-->
        <property name="loginUrl" value="/shiro_login"/>
        <property name="unauthorizedUrl" value="/shiro_login"/>
        <!-- The 'filters' property is not necessary since any declared javax.servlet.Filter bean  -->
        <!-- defined will be automatically acquired and available via its beanName in chain        -->
        <!-- definitions, but you can perform instance overrides or name aliases here if you like: -->
        <property name="filters">
            <util:map>
                <entry key="authc" value-ref="formAuthenticationFilter"/>
                <entry key="authc_mute" value-ref="muteAuthenticationFilter"/>
                <entry key="authc_pda" value-ref="pdaAuthenticationFilter"/>
                <entry key="logout" value-ref="logoutFilter"/>
                <!--<entry key="sysUser" value-ref="sysUserFilter"/>-->
                <!--<entry key="onlineSession" value-ref="onlineSessionFilter"/>-->
                <!--<entry key="syncOnlineSession" value-ref="syncOnlineSessionFilter"/>-->
                <!--<entry key="jCaptchaValidate" value-ref="jCaptchaValidateFilter"/>-->
            </util:map>
        </property>
        <property name="filterChainDefinitions">
            <value>
                /static/** = anon
                /favicon.ico = anon
                /api/tenant/tenant = anon
                /api/tenant/integrate/tenant = anon
                /api/user/password = anon
                /api/pda/** = anon
                /download/** = anon
                /register = anon
                /password = anon
                /api/dts/server/** = anon
                /api/open/order/** = anon
                /api/management/**=anon
                /logout = logout
                /shiro_login = authc
                /api/tenant/integrate/login = authc_mute
                /** = user,perms,roles<!--,sysUser,onlineSession,syncOnlineSession-->
            </value>
        </property>
    </bean>
</beans>
 试验：这里的bean 要想通过property属性注入，需要提供set方法

这里 在自己尝试使用时，web.xml 报错，我就以为是没找到我在新建的spring-test.xml定义的bean，但是这种xml配置，只有在启动时才会跳转寻找（TOdo prove），所以这个红线是 web.xml文件内部的错误！！！

关于如何加载其他的spring-*.xml配置文件
web.xml中
    <context-param>
        <param-name>contextConfigLocation</param-name>
        <param-value>/WEB-INF/spring-*.xml</param-value>
    </context-param>
tip：在全局搜索spring-shiro.xml文件没找到：很可能是这种：spring-*的格式，以后搜索时要注意
import javax.servlet.http.HttpSession;

---

# 草稿

|类|父类|功能|
|---|---|---|
|CustomFormAuthenticationFilter
|CustomLogoutFilter
|FileHandleExportVO
|LoginFormController
|NonFormAuthenticationFilter
|TokenWithSMSCode
|UserRealm



