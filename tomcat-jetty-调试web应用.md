### 利用 tomcat jetty 调试web应用
- **pom.xml** 配置 : tomcat7
``` java
 <plugins>
            <plugin>
                <groupId>org.apache.tomcat.maven</groupId>
                <artifactId>tomcat7-maven-plugin</artifactId>
                <version>2.1</version>
                <configuration>
                    <path>/</path>
                    <port>80</port>
                    <uriEncoding>utf-8</uriEncoding>
                </configuration>
            </plugin>
```
##### mvn 执行方式
```` java
mvn tomcat7:deploy
mvn tomcat7:deploy-only
mvn tomcat7:exec-war
mvn tomcat7:exec-war-only
mvn tomcat7:help
mvn tomcat7:redeploy
mvn tomcat7:redeploy-only
mvn tomcat7:run
mvn tomcat7:run-war
mvn tomcat7:run-war-only
mvn tomcat7:shutdown
mvn tomcat7:standalone-war
mvn tomcat7:standalone-war-only
mvn tomcat7:undeploy
````

- **pom.xml** 配置 : jetty9
````java
 <plugin>
                <groupId>org.eclipse.jetty</groupId>
                <artifactId>jetty-maven-plugin</artifactId>
                <version>9.2.10.v20150310</version>
                <configuration>
                    <httpConnector>
                        <port>80</port>
                    </httpConnector>
                    <scanIntervalSeconds>10</scanIntervalSeconds>
                    <webApp>
                        <contextPath>/</contextPath>
                    </webApp>
                </configuration>
            </plugin>
````
####  mvn 执行方式
``` java
mvn jetty:deploy-war
mvn jetty:effective-web-xml
mvn jetty:help
mvn jetty:run
mvn jetty:run-exploded
mvn jetty:run-forked
mvn jetty:run-war
mvn jetty:start
mvn jetty:stop
```

- ##### 在命令行中都可以不可以debug，但是可以设置通过设置远程调试来debug
- ##### 在intellij 中可以直接在maven projects 面板中选中相应插件的相应处理过程，右键debug运行
- ##### 在eclipse 中可设置debug，然后选取maven debug，然后在命令框中输入要执行的插件及要执行的过程
