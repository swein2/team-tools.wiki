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
* spring boot + shell runner http://docs.spring.io/spring-boot/docs/current/reference/html/deployment-install.html

## ORM
* JPA Wikibook https://en.wikibooks.org/wiki/Java_Persistence/OneToMany
* Hibernate tutorial http://docs.jboss.org/hibernate/annotations/3.5/reference/en/html_single/
*  Issues
  * http://stackoverflow.com/questions/11938253/jpa-joincolumn-vs-mappedby
  * http://stackoverflow.com/questions/35143661/spring-data-jpa-delete-child-entities-instead-of-setting-to-null-  on-update
  * http://stackoverflow.com/questions/17356569/why-is-openjpa-calling-update-before-delete
  * http://stackoverflow.com/questions/29172313/spring-data-repository-does-not-delete-manytoone-entity
  * https://jira.spring.io/browse/DATAJPA-727

## Vaadin
* Vaadin spring integration https://vaadin.com/docs/-/part/framework/advanced/advanced-spring.html
* Handle main view http://stackoverflow.com/questions/19270675/how-to-change-the-main-view-of-a-vaadin-7-application
* spring programmatic autowire http://stackoverflow.com/questions/4540713/add-bean-programatically-to-spring-web-app-context
* vaadin view is created twice https://vaadin.com/forum/#!/thread/3395652/3395651
* JUL http://stackoverflow.com/questions/6020545/java-util-logging-logger-to-logback-using-slf4j
* в vaadin может быть только 1 навигатор  http://stackoverflow.com/questions/20214763/vaadin-7-usage-of-ui-vs-navigatorviews
* new grid control https://morevaadin.com/content/table-dead-long-live-grid
* http://stackoverflow.com/questions/13338116/vaadin-multiple-links-in-one-field-on-the-table
* https://vaadin.com/docs/-/part/framework/components/components-table.html

## LowLatency
* Everything You Know About Latency Is Wrong http://bravenewgeek.com/everything-you-know-about-latency-is-wrong/
* "How NOT to Measure Latency" by Gil Tene  https://www.youtube.com/watch?v=lJ8ydIuPFeU&feature=youtu.be
* Java Chronicle http://chronicle.software/products/chronicle-queue/

## Jvm & GC Tuning
* G1 & Parallel GC (RU) https://habrahabr.ru/post/269863/
* G1 vs Paralles GC comparison (RU) https://habrahabr.ru/company/getintent/blog/302910/
* jvm options http://q-redux.blogspot.ru/2011/01/inspecting-hotspot-jvm-options.html
* jvm options http://javarevisited.blogspot.ru/2011/11/hotspot-jvm-options-java-examples.html
* gc tuning http://www.oracle.com/technetwork/java/javase/gc-tuning-6-140523.html
* gc log analyzers
  * http://fasterj.com/tools/gcloganalysers.shtml
  * http://gceasy.io/
* java object layout http://openjdk.java.net/projects/code-tools/jol/
* java 8 parameters http://docs.oracle.com/javase/8/docs/technotes/tools/unix/java.html

###Java Distributed 
* Coordination & communication for a cluster node http://atomix.io/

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

##Java Frameworks
* All java frameworks & tools by type https://github.com/akullpp/awesome-java
* Good java stack eplained https://dzone.com/articles/zlwell-written-java
* ByteCode
  * http://bytebuddy.net/
  * JavaAssist 
* RxJava (RU) https://habrahabr.ru/post/309154/

## Java:Coding
  * Optional https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained
  * JMM
    * (RU) http://www.javaspecialist.ru/2011/06/java-memory-model.html
  * Microbenchmarks https://groups.google.com/forum/#!msg/mechanical-sympathy/m4opvy4xq3U/7lY8x8SvHgwJ
  * java 8 time api
    * ex https://gist.github.com/mscharhag/9195718
    * tutorial http://www.journaldev.com/2800/java-8-date-localdate-localdatetime-instant
    * tutorial (RU) https://habrahabr.ru/post/274905/
  * code generation
    * java assist http://tapestryjava.blogspot.ru/2006/09/javassist-vs-every-other-bytecode.html
    * janino
  * FP calculations in depth https://web.archive.org/web/20120819091816/http://www.concentric.net/~ttwang/tech/javafloat.htm

## Java:Concurrency
  * JMM https://habrahabr.ru/post/133981/
  * Memory barriers (in general) http://scrutator.me/post/2015/05/16/memory_barriers.aspx
  * Publish via final http://stackoverflow.com/questions/22565155/cheapest-way-of-establishing-happens-before-with-non-final-field
  * Context switch time on Linux http://blog.tsunanet.net/2010/11/how-long-does-it-take-to-make-context.html
  * Java Threading Overhead (ru) https://habrahabr.ru/company/hh/blog/280892/

## Networking
* Nice & fast cryo-over-tcp library https://github.com/EsotericSoftware/kryonet
  * see https://github.com/EsotericSoftware/kryo#quickstart
  * see 
* JVM Serializers https://github.com/eishay/jvm-serializers/wiki
* Odnoklassniki RPC https://github.com/odnoklassniki/one-nio/wiki
* Shared Memory Sockets https://github.com/pcdv/jocket

## Logging
* MinLog https://github.com/EsotericSoftware/minlog
* Log4j2 & GC Free https://logging.apache.org/log4j/2.x/manual/garbagefree.html
* Log4j GC Free logging
    http://stackoverflow.com/questions/38097884/log4j-gc-free-performance
    https://logging.apache.org/log4j/2.x/manual/garbagefree.html#Layouts


## Compression
* http://facebook.github.io/zstd/

## Low Latency
* http://www.coralblocks.com/
* Latensy measurement util https://github.com/LatencyUtils/LatencyUtils
* Latensy measurement https://groups.google.com/forum/#!topic/mechanical-sympathy/I4JfZQ1GYi8
* HdrHistogram https://github.com/HdrHistogram/HdrHistogram

## Serialization formats
* Protobuf 
   * https://habrahabr.ru/post/310032/ , http://www.protostuff.io/documentation/runtime-schema/
   * Protobuf https://developers.google.com/protocol-buffers/docs/reference/
   * Grpc http://www.grpc.io/docs/guides/
* CapNProto https://capnproto.org/
* Protobuf vs Json http://blog.codeclimate.com/blog/2014/06/05/choose-protocol-buffers/





## OAuth
* https://habrahabr.ru/company/hh/blog/278957/


## Drools
* https://github.com/droolsjbpm/drools/blob/master/drools-examples/src/main/resources/org/drools/examples/petstore/PetStore.drl