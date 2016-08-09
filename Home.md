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


## Software Engineering:Conceptions
* Event sourcing http://martinfowler.com/eaaDev/EventSourcing.html
* Disruptor http://lmax-exchange.github.io/disruptor/
* Why Linked List sux http://larshagencpp.github.io/blog/2016/05/01/a-cache-miss-is-not-a-cache-miss


## Cluster:Messaging
* Kafka
  * Tutorial http://kafka.apache.org/documentation.html
  * Kafka Explained http://www.michael-noll.com/blog/2013/03/13/running-a-multi-broker-apache-kafka-cluster-on-a-single-node/
  * Kafka + MQTT http://www.slideshare.net/kellogh/mqtt-kafka-33100776
  * Kafka MQTT Plugin (check it!)
  * Partitioning 
    * http://stackoverflow.com/questions/18202986/kafka-partitioner-class-assign-message-to-partition-within-topic-using-key 
    * http://stackoverflow.com/questions/17205561/data-modeling-with-kafka-topics-and-partitions
    * http://kafka.apache.org/documentation.html#consumerconfigs see partition.assignment.strategy
  * Performance https://engineering.linkedin.com/kafka/benchmarking-apache-kafka-2-million-writes-second-three-cheap-machines
  * Performance#2 http://kafka.apache.org/07/performance.html
  * Java Api tutorial http://www.confluent.io/blog/tutorial-getting-started-with-the-new-apache-kafka-0.9-consumer-client
* MongoDB as Message Queue  http://www.slideshare.net/mongodb/mongodb-as-message-queue
* HornetQ http://hornetq.jboss.org/ , http://docs.jboss.org/hornetq/2.4.0.Final/docs/user-manual/html/index.html
* Hermes, http api over Kafka+Zookeper+Graphite http://hermes-pubsub.readthedocs.io/en/latest/
* RabbitMQ - good ampq message broker written in erlang
  * latency 300mks http://stackoverflow.com/questions/1919472/low-latency-large-scale-message-queuing
  * latency measurements https://www.rabbitmq.com/blog/2012/04/17/rabbitmq-performance-measurements-part-1/
  * Case https://blog.pivotal.io/labs/labs/synchronizing-1000s-mobile-phones-rabbitmq
  * Case http://www.highload.ru/2015/abstracts/1879.html
  * sharding https://github.com/rabbitmq/rabbitmq-sharding
* ZeroMQ - Pub-Sub via Sockets
  * book http://zguide.zeromq.org/page:all
  * java implementation https://github.com/zeromq/jeromq
* Aeron HFT message system - a replicated persistent log of messages,  Aeron fits is TCP, but with the option of reliable multicast delivery
  * Site https://github.com/real-logic/Aeron
  * Intro http://highscalability.com/blog/2014/11/17/aeron-do-we-really-need-another-messaging-system.html
* fast-cast - hp low latency reliable multicast messaging
  * https://github.com/RuedigerMoeller/fast-cast
* Custom use-cases
  * Message Queuing on a Large Scale: IMVUs stateful real-time message queue for chat and games http://www.slideshare.net/JonWatte/message-queuing-on-a-large-scale-imvus-stateful-realtime-message-queue
* SAAS
  * PubNub - global scale realtime messaging for mobile & IoT https://www.pubnub.com/
  * Twilio - cloud messaging, video, and auth API https://www.twilio.com/
* Elastic Search
  * use-case https://habrahabr.ru/company/yandex/blog/303282/#comment_9657818


### Cluster:Use-Cases
* Linked In - No single point of failure systems https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying
* Server Density - https://blog.serverdensity.com/server-alerts-a-step-by-step-look-behind-the-scenes/ , https://blog.serverdensity.com/replacing-rabbitmq-with-mongodb/

## Cluster:Management
* Kubernetes http://kubernetes.io/docs/admin/resourcequota/
* Swarm v. Fleet v. Kubernetes v. Mesos https://www.oreilly.com/ideas/swarm-v-fleet-v-kubernetes-v-mesos
* Helix (API) http://helix.apache.org/
* Spring-Cloud http://projects.spring.io/spring-cloud/, http://www.javaworld.com/article/2927920/cloud-computing/build-self-healing-distributed-systems-with-spring-cloud.html 


## Cluser:Logs
* NXLOG or LogStash or Graylogs2
* LogStash + ElasticSearch (+optionally Kibana)
* Distributed Log Library https://github.com/jkff/greg
* Parse Log & Visualize concurrent events http://jkff.info/software/timeplotters/
* Comparison http://blog.takipi.com/the-7-log-management-tools-you-need-to-know/
* graylog (OPENSOURCE) https://www.graylog.org/ 
* logstash (OPENSOURCE) https://www.elastic.co/products/logstash
* splunk http://www.splunk.com/
* loggly https://www.loggly.com/

## Cluster:LowLatency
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

## Relational DB
* Table partitioning benefits http://dba.stackexchange.com/questions/62707/is-table-partitioning-improving-performance-is-it-worth-it
* Composite Primary Keys http://stackoverflow.com/questions/3048154/indexes-and-multi-column-primary-keys
* MySQL http://www.mysql.com/
* MariaDB https://mariadb.com/
* SQL Java lib http://jdbi.org/
* JPA 2.1 Features http://www.thoughts-on-java.org/jpa-21-overview/
* Spring Data http://docs.spring.io/spring-data/jpa/docs/current/reference/html/
* UUIDs are bad https://rclayton.silvrback.com/do-you-really-need-a-uuid-guid
* Flyway schema migration tool https://flywaydb.org/getstarted/how
* Toad Data Modeller http://software.dell.com/products/toad-data-modeler/
* db partitioning benefits http://dba.stackexchange.com/questions/62707/is-table-partitioning-improving-performance-is-it-worth-it
* JDBC 
  * Hikari connection pool https://brettwooldridge.github.io/HikariCP/
* PostresSQL https://www.postgresql.org/
  * PostgresSQL clustering wiki https://wiki.postgresql.org/wiki/Replication,_Clustering,_and_Connection_Pooling
  * Postgres­-XC, GridSQL, Stado, StormDB, Postgres-XL
  * pgbouncer + haproxy >> pgpool
  * Optimize for testing http://stackoverflow.com/questions/9407442/optimise-postgresql-for-fast-testing/9407940#9407940
  * DataTypes https://www.postgresql.org/docs/9.3/static/datatype.html
  * PostgreXL http://www.postgres-xl.org
  * PostgreXl config example (RU) https://habrahabr.ru/post/253017/
* mysql 
  * distributed transactions https://www.percona.com/live/mysql-conference-2013/sites/default/files/slides/XA_final.pdf
  * multi-master https://www.percona.com/live/mysql-conference-2013/sites/default/files/slides/mysql-multi-master-state-of-art-2013-04-24_0.pdf
  * multi-master http://www.slideshare.net/datacharmer/state-of-the-art-of-mysql-replication-and-clustering
  * multi-master  http://www.slideshare.net/isotopp/mysql-replication-topologies-and-architectures?next_slideshow=1

## Git
* BOOKS
  * Pro Git (EN) https://git-scm.com/book/en/v2 (RU) https://git-scm.com/book/ru/v2/
  * Ry Git Book http://rypress.com/tutorials/git/index
  * git cheat sheet (RU) https://medium.com/@ABatickaya/%D1%88%D0%BF%D0%B0%D1%80%D0%B3%D0%B0%D0%BB%D0%BA%D0%B0-%D0%BF%D0%BE-git-55eeea487676#.emdis2exj
  * interactive cheatsheet http://ndpsoftware.com/git-cheatsheet.html
* Git GUI clients for windows
  * https://www.sourcetreeapp.com/
  * https://www.gitkraken.com/
  * https://tortoisegit.org/
* Git Installation For Windows
  * install git for windows https://git-for-windows.github.io/
  * install private key (use OPENSSH KEYS ONLY)
    * register public key on the server
    * copy private key to file %HOME%\.ssh\id_rsa
    * open git bash, run to check the key: ssh git@redmine.in -p 56777
  * cache password: edit %git%\etc\bash.bashrc, add these lines
    eval `ssh-agent`
    ssh-add
  * @see 
    http://serverfault.com/questions/194567/how-do-i-tell-git-for-windows-where-to-find-my-private-rsa-key/198614#198614
    http://guides.beanstalkapp.com/version-control/git-on-windows.html
* Pretty Print http://stackoverflow.com/questions/1057564/pretty-git-branch-graphs
* Git Flow explained http://nvie.com/posts/a-successful-git-branching-model/
* GitHubFlow vs GitLabFlow vs GitFlow http://stackoverflow.com/questions/18188492/what-are-the-pros-and-cons-of-git-flow-vs-github-flow/35915110#35915110
* Git Flow is harmful https://habrahabr.ru/company/at_consulting/blog/283326/
* GibHub tricks (RU) https://habrahabr.ru/company/2gis/blog/306166/

## DevOps
* capistrano
  * docs http://capistranorb.com/#
  * docs https://github.com/capistrano/capistrano/blob/master/README.md

## Java:Coding
  * Optional https://github.com/google/guava/wiki/UsingAndAvoidingNullExplained
  * JMM
    * (RU) http://www.javaspecialist.ru/2011/06/java-memory-model.html
  * Microbenchmarks https://groups.google.com/forum/#!msg/mechanical-sympathy/m4opvy4xq3U/7lY8x8SvHgwJ


## AI
  * Deep Learning intro (RU) https://geektimes.ru/company/mailru/blog/278326/

## Web
  * Browser Optimizations for content prefetch https://www.igvita.com/posa/high-performance-networking-in-google-chrome/

