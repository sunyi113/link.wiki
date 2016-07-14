
客户端代码，很简单滴，相信你们看看就懂了...

```java
LinkApplicationContext.setRegistryUrl("192.168.1.120:2181");// 注册中心地址，写法按照 具体注册中心实现要求，默认 zk

		LinkApplicationContext.initialization();

		InvocationBootstrap invocationBootstrap = InvocationBootstrap.getInstance();

		InvocationConfig<HelloService> helloServiceInvocationConfig = new InvocationConfig<HelloService>();
		helloServiceInvocationConfig.setInterfaceClass(HelloService.class);
		helloServiceInvocationConfig.setTimeout(1000L);

		HelloService proxy = invocationBootstrap.getProxy(helloServiceInvocationConfig);

		String result = proxy.say("我想去旅游...");
		System.out.println(result);
```


服务端代码， 一样很简单， 随便看看好了..

```java
LinkApplicationContext.setRegistryUrl("192.168.1.120:2181");
LinkApplicationContext.setServerPort(10001); // 可以不填写

LinkApplicationContext.initialization();

ServerBootstrap serverBootstrap = ServerBootstrap.getInstance();

ServerConfig<HelloService> serverConfig = new ServerConfig<HelloService>();
serverConfig.setInterfaceClass(HelloService.class);
serverConfig.setServerImplement(new HelloServiceImpl());

serverBootstrap.exportServer(serverConfig);
```

就这样，结束了