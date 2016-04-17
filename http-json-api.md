# 基于http json api接口开发
#### 本章主要讲解spring+jackson 开发基于http的 json输出格式的restfull接口
1. 主要配置
- pom 中依赖jackson
``` java
       <faster.jackson>2.7.3</faster.jackson>

        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-databind</artifactId>
            <version>${faster.jackson}</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-annotations</artifactId>
            <version>${faster.jackson}</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.core</groupId>
            <artifactId>jackson-core</artifactId>
            <version>${faster.jackson}</version>
        </dependency>
        <dependency>
            <groupId>com.fasterxml.jackson.dataformat</groupId>
            <artifactId>jackson-dataformat-xml</artifactId>
            <version>${faster.jackson}</version>
        </dependency>
```
这里采用faster jackson,jackson 1版本已经不提供新特性的增加，制作bugfix，jackson 2版本即 faster jackson会有新的发展，同时维护也较多。

- 配置消息转化器
spring.xml 配置
```java
<annotation-driven>
        <message-converters register-defaults="true">
            <beans:ref bean="mappingJackson2HttpMessageConverter"/>
        </message-converters>
    </annotation-driven>

 <beans:bean id="mappingJackson2HttpMessageConverter"
                class="org.springframework.http.converter.json.MappingJackson2HttpMessageConverter">
        <beans:property name="supportedMediaTypes">
            <beans:list>
                <beans:value>application/json;charset=UTF-8</beans:value>
                <beans:value>text/html;charset=UTF-8</beans:value>
            </beans:list>
        </beans:property>
    </beans:bean>
```

- controllor 配置
``` java
@RequestMapping(value = "/api/v1/user/save", method = RequestMethod.GET)
    @ResponseBody
    public ApiResponse saveUser(
            HttpServletRequest request,
            @RequestParam(required = true,name = "userName",defaultValue = "yanrc") String name) throws InvocationTargetException, IllegalAccessException {
        UserDto userDto = new UserDto();
        userDto.setName(name);

        User user = new User();
        BeanUtils.copyProperties(user,userDto);
        user.setId(100);

        return new ApiResponse(new DefaultResult<User>(user));
    }
```
- UserDto,User
``` java
public class UserDto {
    private Integer id;
    private String name;
    private String password;
    private String mobile;
    private String email;
    }

    public class User {
        private Integer id;
        private String name;
        private String password;
        private String mobile;
        private String email;
        }
```
2. 请求-响应
* 以下是Firefox发出的http请求：**注意不同浏览器发出的请求略有不同，在做cs程序联调的时候要特别注意，
不要以为接口在浏览器没有问题，在客户端中就没有问题，一定要协议一致**
``` java
POST /api/v1/user/save?name=1111 HTTP/1.1
Host: 10.165.120.9
User-Agent: Mozilla/5.0 (Windows NT 6.1; WOW64; rv:45.0) Gecko/20100101 Firefox/45.0
Accept: text/html,application/xhtml+xml,application/xml;q=0.9,*/*;q=0.8
Accept-Language: zh-CN,zh;q=0.8,en-US;q=0.5,en;q=0.3
Accept-Encoding: gzip, deflate
Content-Type: application/json
Content-Length: 4
Connection: close

{aa}
```
#### (1) 请求行 (2) 请求头 (3) 请求行(回车换行，请求内容)


* 响应
``` java
HTTP/1.1 200 OK
Date: Sun, 17 Apr 2016 10:00:51 GMT
Content-Type: text/html;charset=UTF-8
Connection: close
Server: Jetty(9.2.10.v20150310)

{"head":{"code":"200","msg":"æå","time":"2016-04-17 18:00:51"},"body":{"id":100,"name":"yanrc","password":null,"mobile":null,"email":null}}
```

#### (1) 响应行 (2) 响应头 (3) 响应行(回车换行，响应内容)

在浏览器的接口中成功返回了一个json字符串，**但是这个结果是有问题的**，请注意这个  *Content-Type: text/html;charset=UTF-8* ,原则
上，这既然是一个json风格的restful接口，那么返回的是 *Content-Type: application/json;charset=UTF-8*

3. http 请求中的Content-Type讲解

 在http请求中，我们都是使用Content-Type来指定不同请求的格式，但是很少人能说出它那那个容许有多少值。
- ** Conttent-Type*:http请求中MediaType(媒体信息类型)，即http请求中请求体数据类型信息。它的表示方法如下：
``` java
type/subtype(;parameter)? type
```
- **type**: 主类型，任意的字符串，如text，如果是*号代表所有；
- **subtype**: 子类型，任意的字符串，如html，如果是*号代表所有；
- **parameter**: 可选，一些参数，如Accept请求头的q参数， Content-Type的 charset参数。

如上例中：
- 请求的*Content-Type: application/json* 表示该http请求请求体的数据类型为json格式。
- 响应中*Content-Type: text/html;charset=UTF-8* 表示该响应的响应体为html 文本，编码格式为UTF-8

4. 常见的媒体格式类型如下：
- **text/html** ： HTML格式
- **text/plain** ：纯文本格式
- **text/xml** ：  XML格式
- **image/gif** ：gif图片格式
- **image/jpeg** ：jpg图片格式
- **image/png**：png图片格式

**以application开头的媒体格式类型**：
- **application/xhtml+xml** ：XHTML格式
- **application/xml**     ： XML数据格式
- **application/atom+xml**  ：Atom XML聚合格式
- **application/json**   ： JSON数据格式
- **application/pdf**       ：pdf格式
- **application/msword** ： Word文档格式
- **application/octet-stream** ： 二进制流数据（如常见的文件下载）
- **application/x-www-form-urlencoded**： <form encType=””>中默认的encType，form表单数据被编码为key/value格式发送到服务器（表单默认的提交数据的格式）
   另外一种常见的媒体格式是上传文件之时使用的
- **multipart/form-data**： 需要在表单中进行文件上传时，就需要使用该格式
     以上就是我们在日常的开发中，经常会用到的若干content-type的内容格式。

4. http 请求中的Accept讲解
它表示http请求发出去后，希望响应的结果类型，服务端根据该字段来产生请求者想要的内容。
当你有如下Accept头，将遵守如下规则进行应用：
- **Accept：text/html,application/xml,application/json**
      将按照如下顺序进行produces的匹配 ①text/html ②application/xml ③application/json
- **Accept：application/xml;q=0.5,application/json;q=0.9,text/html**
      将按照如下顺序进行produces的匹配 ①text/html ②application/json ③application/xml, 参数为媒体类型的质量因子，越大则优先权越高(从0到1)
- **Accept：*/*,text/*,text/html**
      将按照如下顺序进行produces的匹配 ①text/html ②text/* ③*/*

    **即匹配规则为：最明确的优先匹配。**






