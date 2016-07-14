
相信你是个聪明人，能理解背后的逻辑...


* 客户端的 Spring 配置
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:link="http://link.sunyi.io/schema/link-1.0"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
       http://link.sunyi.io/schema/link-1.0 http://link.sunyi.io/schema/link-1.0.xsd
       ">

    <link:application registry-url="192.168.1.120:2181"/>

    <link:invocation id="helloServiceImpl" interface="io.sunyi.link.demo.spring.HelloService"/>


</beans>

```


* 服务端的 Spring 配置 
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
       xmlns:link="http://link.sunyi.io/schema/link-1.0"
       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
       xsi:schemaLocation="
       http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
       http://link.sunyi.io/schema/link-1.0 http://link.sunyi.io/schema/link-1.0.xsd
       ">

    <bean id="helloServiceImpl" class="io.sunyi.link.demo.spring.HelloServiceImpl"/>

    <link:application registry-url="192.168.1.120:2181" server-port="10001"/>

    <link:server interface="io.sunyi.link.demo.spring.HelloService" ref="helloServiceImpl"/>

</beans>
```