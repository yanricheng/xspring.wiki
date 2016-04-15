### 不同环境配置不同profiles
#### 两种方式配置profile
- **单独filter**：
````java
<profiles>
        <profile>
            <id>dev</id>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
            <build>
                <filters>
                    <filter>${project.basedir}/src/main/resources/env/dev/config.properties</filter>
                </filters>
            </build>
        </profile>
  </profiles>
````
``` java
<resources>
            <resource>
                <!-- resources目录下的所有文件都进行过滤 -->
                <directory>src/main/resources</directory>
                <filtering>true</filtering>
                <excludes>
                    <!-- 排除env目录 -->
                    <exclude>env/**/*</exclude>
                </excludes>
            </resource>
        </resources>

```
- **统一filter**：方法
``` java
 <profiles>
       <!-- 开发环境，默认激活 -->
       <profile>
           <id>dev</id>
           <properties>
              <env>dev</env>
           </properties>
           <activation>
              <activeByDefault>true</activeByDefault><!--默认启用的是dev环境配置-->
           </activation>
       </profile>
  </profiles>
```

``` java
<resources>
        <resource>
            <directory>src/main/resources</directory>
            <filtering>true</filtering>
        </resource>
    </resources>
```
###### 统一放在src/main/filters目录下，注意这个filter的配置有个filter-${env}.properties,这个${env}变量就是在父pom.xml中定义的profile的id,当通过命令行mvn package –P${profileId}时，按${env}变量就会用实际传入的值替换，从而达到针对不同环境采用不同配置文件的目的。

``` java
<filters>
        <filter>src/main/filters/filter-${env}.properties</filter>
    </filters>
```

###### 最终打包通过 mvn clean package -Pdev