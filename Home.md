# UrlShortener
[中文文档][zh_overview]

# Overview
UrlShortener is a quick, open-source project for shortening URL, you can easily host your own URL shortener service with it, similar to [TinyURL.com][tinyurl] and [百度短网址][dwz], plus basic statistics over the data.

# Features
- Development based on Spring Boot and Redis.
- Support for configuring blacklist for long URL via domains.
- Providing HTTP-based APIs for shortening a URL and get the original URL.
- Providing extended HTTP-based APIs for data statistics, such as the most top N visited short URLs.
- Support for building docker image by a maven plugin named dockerfile-maven-plugin.

# Quick Start
  >  The minimum requirements to run the quick start are: 
  >  * JDK 1.8 or above
  >  * Git
  >  * Maven 3.5.3 or above
  >  * Redis server
  >  * Docker Engine
  >  * A Java IDE like IntelliJ IDEA (optional)
  
  1. Clone
     ```
     > git clone https://github.com/rupertw/url-shortener.git
     > cd url-shortener
     ```
  2. Modifiy application.properties, blacklist
     ``` 
     #默认8080端口
     #server.port=80
     
     #域名
     url.shortener.service.host=http://www.me
   
     #SnowFlake
     snowflake.datacenterId=1
     snowflake.machineId=1
   
     #Redis
     spring.redis.host=localhost
     spring.redis.port=6379
     spring.redis.password=todo
     spring.redis.database=1
     ...
     ```
     ``` 
     #xxx.com
     yyy.com
     ```
  3. Build an image from the Dockerfile
     ```
     > mvn -DskipTests clean package -U
     > mvn dockerfile:build
     ```
  4. Create a container layer over the new image, and then start it
     ```
     > docker run -p 80:8080 rupertw/url-shortener:1.0.0.RELEASE
     ```
  5. Test the HTTP-based APIs
     ```
     www.me/shorten?url=https://github.com/rupertw/url-shortener
     www.me/original?surl=http://www.me/cu9Wsskgwd
     www.me/statistics/topnVisit?topn=5
     ```

# Reference
* [如何将一个长URL转换为一个短URL？](https://blog.csdn.net/xlgen157387/article/details/80026452)
* [SpringMVC4.1之Controller层最佳实践](https://github.com/kuitos/kuitos.github.io/issues/9)

[zh_overview]:https://github.com/rupertw/url-shortener/wiki/zh_overview
[tinyurl]:https://tinyurl.com/
[dwz]:http://dwz.cn/