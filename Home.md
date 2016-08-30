Make it run, make it right, make it fast.

## Code-Examples
  * http://www.programcreek.com
  * https://samebug.io/

## Spring
* spring boot starter https://start.spring.io/
* spring boot web 
  * http://www.baeldung.com/spring-boot-application-configuration
  * with vaadin https://spring.io/guides/gs/crud-with-vaadin/
* spring bean lifecycle phases http://tech-tauk.blogspot.ru/2010/11/spring-bean-life-cycle-phases.html
* spring lifecycle#2 org.springframework.orm.jpa.JpaTransactionManager#setBeanFactory
* fixes
  * spring add interface breaks autowired (@EnableTransactionManagement(mode= AdviceMode.ASPECTJ)) http://stackoverflow.com/questions/24904269/implementing-beannameaware-breaks-autowired
* spring boot tutorial http://docs.spring.io/spring-boot/docs/current/reference/html/
* spring better application events https://spring.io/blog/2015/02/11/better-application-events-in-spring-framework-4-2
* spring boot properties https://docs.spring.io/spring-boot/docs/current/reference/html/common-application-properties.html
* spring boot example projects https://github.com/spring-projects/spring-boot/tree/master/spring-boot-samples
* spring proxy mode http://stackoverflow.com/questions/15568112/using-proxy-target-class-true-with-spring-beans
* spring boot + logback http://stackoverflow.com/questions/21723324/dlogback-configurationfile-logback-xml-ignored-when-running-spring-boot

## Software Engineering:Conceptions
* Event sourcing http://martinfowler.com/eaaDev/EventSourcing.html
* Disruptor http://lmax-exchange.github.io/disruptor/
* Why Linked List sux http://larshagencpp.github.io/blog/2016/05/01/a-cache-miss-is-not-a-cache-miss



## LowLatency
* Everything You Know About Latency Is Wrong http://bravenewgeek.com/everything-you-know-about-latency-is-wrong/
* "How NOT to Measure Latency" by Gil Tene  https://www.youtube.com/watch?v=lJ8ydIuPFeU&feature=youtu.be
* Java Chronicle http://chronicle.software/products/chronicle-queue/




## Process
* [Software Release Management For Small Teams](https://www.toptal.com/devops/guide-release-management-for-small-teams?utm_source=toptal&utm_medium=user&utm_campaign=blog_box&utm_content=lateral#remote-developer-job)
* How to Deploy Software https://zachholman.com/posts/deploying-software




###GC Tuning
* G1 & Parallel GC (RU) https://habrahabr.ru/post/269863/

###Networking
* Nice & fast cryo-over-tcp library https://github.com/EsotericSoftware/kryonet
* JVM Serializers https://github.com/eishay/jvm-serializers/wiki
* Odnoklassniki RPC https://github.com/odnoklassniki/one-nio/wiki
* Shared Memory Sockets https://github.com/pcdv/jocket

###Java Distributed 
* Coordination & communication for a cluster node http://atomix.io/

##Markdown
* Markdown reference https://github.com/adam-p/markdown-here/wiki/Markdown-Cheatsheet

## Formats
* JSON https://learnxinyminutes.com/docs/json/

##Rest & HTTP
* Undertow http://undertow.io/
  * docs http://undertow.io/undertow-docs/undertow-docs-1.3.0/
  * variables http://undertow.io/undertow-docs/undertow-docs-1.3.0/predicates-attributes-handlers.html
* URI Builder library https://github.com/damnhandy/Handy-URI-Templates
* Fast
  * HTTP servers performance https://www.techempower.com/benchmarks/#section=data-r12&hw=peak&test=plaintext
  * JAX-RS Performance comparison https://github.com/smallnest/Jax-RS-Performance-Comparison
  * rapidoid http://www.rapidoid.org/documentation.html
* REST API Best Practices & Design http://www.vinaysahni.com/best-practices-for-a-pragmatic-restful-api
* RestEASY vs Jersey vs CXF http://dummywarhead.blogspot.ru/2014/12/performance-comparison-of-jax-rs-20.html
* Low latency http servlets http://blog.paralleluniverse.co/2016/03/30/http-server-benchmark/
* transport: tomcat, jetty
* jax-rs impl: cxf, jersey, resteasy
* json obj mapper: jackson https://github.com/FasterXML/jackson-databind/
  * tutorial#1 http://wiki.fasterxml.com/JacksonInFiveMinutes
  * examples#1 http://www.mkyong.com/java/jackson-2-convert-java-object-to-from-json/
* REST Documentation generator
  * Carte https://github.com/Wiredcraft/carte , ex: http://wiredcraft.com/carte/
  * Swagger https://github.com/swagger-api/swagger-core/wiki/Swagger-Core-JAX-RS-Project-Setup-1.5.X
* Undertow http://undertow.io/
  * docs http://undertow.io/undertow-docs/undertow-docs-1.3.0/index.html
  * example with jaxrs http://www.thedevpiece.com/building-microservices-undertow-cdi-jaxrs/

# Monitoring
* graphite
  * install guide https://anomaly.io/install-graphite-centos/
  * statsd
    * statsd https://github.com/etsy/statsd/blob/master/docs/metric_types.md
    * statsd java api http://blog.mirajavora.com/logging-custom-metrics-with-statsd/
* DripSat - good saas app monitoring https://dripstat.com/

# Hashes
* Best Hash Functions for password https://codahale.com/how-to-safely-store-a-password/

# UI-templating
* moqups.com
* balsamiq mockups


##Java Frameworks
* All java frameworks & tools by type https://github.com/akullpp/awesome-java
* Good java stack eplained https://dzone.com/articles/zlwell-written-java
* ByteCode
  * http://bytebuddy.net/
  * JavaAssist 

## Interview & Training 
* https://leetcode.com/
* https://hackerrank.com
* Amazon interview (RU) https://habrahabr.ru/post/305340/

## Elearing / Massive Open Online Course
* Programming courses in Java,PHP,.. lots (RU)  https://geekbrains.ru/
* https://ru.hexlet.io/courses
* https://stepic.org/

## RTB
* http://tech.adroll.com/#
* https://blog.thumbtack.net/everyone-wants-to-do-real-time-bidding/
* https://aws.amazon.com/blogs/aws/real-time-ad-impression-bids-using-dynamodb/
* http://jugnu-life.blogspot.com/2014/07/large-scale-real-time-bidding.html
* https://cloud.google.com/solutions/real-time-bidder-solution-for-google-cloud-platform#managed_database_solution
* http://www.adopsinsider.com/ad-exchanges/cookie-syncing/
* http://www.adopsinsider.com/header-bidding/header-bidding-step-by-step/
* http://www.slideshare.net/helenaedelson/leveraging-kafka-for-big-data-in-real-time-bidding-analytics-ml-campaign-management-for-globally-distributed-data-flows
* http://www.adopsinsider.com/ad-serving/how-does-ad-serving-work/
* http://www.adopsinsider.com/ad-ops-basics/what-are-ad-tags/

## To-Watch
* Linux guide (RU) https://vk.com/wall-54530371_68714
* Devops: Site reliability engineering https://habrahabr.ru/company/piter/blog/281673/

## Fun
* Cloud containers https://habrahabr.ru/post/276539/
* Docker https://zwischenzugs.wordpress.com/2016/04/12/hitler-uses-docker-annotated/

## Machine Learning
* Краткий курс (Computer Science Center) http://vk.com/wall-54530371_78353
* Полный курс (ШАД) https://www.youtube.com/playlist?list=PLJOzdkh8T5kp99tGTEFjH_b9zqEQiiBtC
* Deep Learning https://habrahabr.ru/company/surfingbird/blog/307204/
* Топ 100 постов по ML https://habrahabr.ru/post/307598/

## DevOps
* capistrano
  * docs http://capistranorb.com/#
  * docs https://github.com/capistrano/capistrano/blob/master/README.md

## Java:Coding
  * Optional https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained
  * JMM
    * (RU) http://www.javaspecialist.ru/2011/06/java-memory-model.html
  * Microbenchmarks https://groups.google.com/forum/#!msg/mechanical-sympathy/m4opvy4xq3U/7lY8x8SvHgwJ
  * java 8 time api
    * ex https://gist.github.com/mscharhag/9195718
    * tutorial (RU) https://habrahabr.ru/post/274905/
  * code generation
    * java assist http://tapestryjava.blogspot.ru/2006/09/javassist-vs-every-other-bytecode.html
    * janino

## Java:Concurrency
  * JMM https://habrahabr.ru/post/133981/
  * Memory barriers (in general) http://scrutator.me/post/2015/05/16/memory_barriers.aspx
  * Publish via final http://stackoverflow.com/questions/22565155/cheapest-way-of-establishing-happens-before-with-non-final-field

## AI
  * Deep Learning intro (RU) https://geektimes.ru/company/mailru/blog/278326/

## Web
  * Browser Optimizations for content prefetch https://www.igvita.com/posa/high-performance-networking-in-google-chrome/
  * http caching http://webmasters.stackexchange.com/questions/79664/earliest-browsers-that-support-if-modified-since-or-if-none-match-headers
  * Selenium web driver https://comaqa.gitbooks.io/selenium-webdriver-lectures/content/webdriver_intro/osnovnie_metodi_selenium_webdriver_api.html

