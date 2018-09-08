# UrlShortener
[中文文档][zh_overview]

# Overview
UrlShortener ia a service for shortening URL, similar to [百度短网址][dwz] and [新浪短网址][sina].

# Features
- Development based on Spring Boot and Redis.
- Providing HTTP-based APIs for shortening a URL and get the original URL.
- Providing extended HTTP-based API for data statistics, such as the most top N visited short URLs.
- Support for building docker image by a maven plugin named dockerfile-maven-plugin.

# Contents
  >  The minimum requirements to run the quick start are: 
  >  * JDK 1.8 or above
  >  * A java-based project management software like [Maven][maven]
  >  * Redis service
  >  * Docker Engine (optional)

[zh_overview]:https://github.com/rupertw/url-shortener/wiki/zh_overview
[maven]:https://maven.apache.org
[dwz]:http://dwz.cn/
[sina]:http://sina.lt/