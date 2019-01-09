
1.java Web项目是基于Java EE类的，而java项目是基于Java应用程序的
2.java项目主要是面向桌面程序的应用，主要是awt、swing这类的编码，不包括JSP等前台页面的代码，大部分是CS架构的工程和一些jar包

JavaWeb项目是BS架构的系统，是网页的编码，像Jsp、Servlet、Struts这类的， JavaWeb项目部署到服务器上，任何用户都可以通过浏览器来访问。

3.JavaWeb项目的Java文件是tomcat服务器来触发的，脱离了web服务器就无法启动。而java项目是由main()方法来开始的，直接依赖JVM就能被编译执行。

4.如果说Java项目代码多半在本地，Web项目的代码基本是在远程服务端。当你是Web应用时，比如要建个网站，需要发布到服务器时，应为JavaWeb项目。当你做分布式系统时，也就是你做的只是一个服务，对外发布也只是一个服务的时候，需要建立Web Services Project(不理解可以先研究下webservices)。当你仅仅是需要JDK来运行一些本地代码的时候，只需要建Java Project就可以了。

5.本质区别是：编译后路径！虚拟机执行的是class文件而不是Java文件，而我们不论哪种项目都是写的java文件

参考博文：http://www.imooc.com/article/details/id/263345