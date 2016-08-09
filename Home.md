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

## BigData:Sites
* http://highscalability.com/
* http://ruhighload.com/

## BigData:Conceptions
* Rendezvous hashing https://en.wikipedia.org/wiki/Rendezvous_hashing
* Book#1 http://dataintensive.net
* Book#2 Highload2014 (RU)
* A book on distrubuted systems http://book.mixu.net/distsys/
* Distributed systems (class program from aphyr) https://github.com/aphyr/distsys-class
* Distributed Systems (A zeromq book) http://zguide.zeromq.org/page:all
* Map-Reduce 
  * Google paper https://www.usenix.org/legacy/publications/library/proceedings/osdi04/tech/full_papers
/dean/dean_html/
  * Google paper http://research.google.com/archive/mapreduce.html
  * Yahoo tutorial https://developer.yahoo.com/hadoop/tutorial/module4.html
  * Hadoop http://blog.matthewrathbone.com/2013/04/17/what-is-hadoop.html
* Google file system http://research.google.com/archive/gfs.html
* Awesome Big Data https://github.com/onurakpolat/awesome-bigdata/blob/master/README.md
* Compare NoSQL DBs https://www.digitalocean.com/community/tutorials/a-comparison-of-nosql-database-management-systems-and-models
* Compare NoSQL DBs http://kkovacs.eu/cassandra-vs-mongodb-vs-couchdb-vs-redis
* Good Big Data Stack http://mammothdata.com/stack/
* Why Avoid NOSQL (RU) http://eax.me/avoid-nosql/
* Big Data Intro https://habrahabr.ru/company/dca/blog/267361/, https://habrahabr.ru/company/dca/blog/268277/, https://habrahabr.ru/company/dca/blog/270453/, https://habrahabr.ru/company/dca/blog/280700/
* Compare NoSQL DBs https://www.linkedin.com/pulse/real-comparison-nosql-databases-hbase-cassandra-mongodb-sahuб benchmark http://www.datastax.com/nosql-databases/benchmarks-cassandra-vs-mongodb-vs-Hbase
* Compare NoSQL DBs http://stackoverflow.com/questions/8987727/advantages-of-databases-like-greenplum-or-vertica-compared-to-mongodb-or-cassand
* Why NoQSL is GOOD http://www.couchbase.com/nosql-resources/what-is-no-sql
* NoSQL Benchmark Compares Aerospike, Cassandra, Couchbase and MongoDB (2013)
  https://www.infoq.com/news/2013/04/NoSQL-Benchmark
  http://www.slideshare.net/bengber/no-sql-presentation-cologne-ben-engber
* CAP theorem
  * СР = согласованность данных, но без постоянной доступности при сетевой распределенности
  * AP = доступность без согласованного состояния при сетевой распределенности
  * CA = ?  произошел дисконнект и система потеряла доступность (пример систем?) EMC storage, 2 ноды шарят диск по оптике
  * CAP explained https://codahale.com/you-cant-sacrifice-partition-tolerance/
  * CAP explained https://www.quora.com/Whats-the-difference-between-CA-and-CP-systems-in-the-context-of-CAP-Consistency-Availability-and-Partition-Tolerance
  * Забудьте САР теорему как более не актуальную https://habrahabr.ru/post/258145/
  *  Linearizability versus Serializability http://www.bailis.org/blog/linearizability-versus-serializability/
**Linearizability**: single-operation, single-object, real-time order, **Serializability**: multi-operation, multi-object, arbitrary total order
  * Consistency -   Atomic, or linearizable, consistency is the condition expected by most web services today. Under this consistency guarantee, there must exist a total order on all operations such that each operation looks as if it were completed at a single instant. This is equivalent to requiring requests of the distributed shared memory to act as if they were executing on a single node, responding to operations one at a time.
  * Availability - For a distributed system to be continuously available, every request received by a non-failing node in the system must result in a response. That is, any algorithm used by the service must eventually terminate … [When] qualified by the need for partition tolerance, this can be seen as a strong definition of availability: even when severe network failures occur, every request must terminate.
  * Partition-tolerance - In order to model partition tolerance, the network will be allowed to lose arbitrarily many messages sent from one node to another. When a network is partitioned, all messages sent from nodes in one component of the partition to nodes in another component are lost. (And any pattern of message loss can be modeled as a temporary partition separating the communicating nodes at the exact instant the message is lost.)
  * PACELC http://dbmsmusings.blogspot.ru/2010/04/problems-with-cap-and-yahoos-little.html
I think the CAP theorem would be better stated as: In any distributed data store, there exists some non-total failure mode that means it must either sacrifice sequential consistency or 100% availability.  
To me, CAP should really be PACELC --- if there is a partition (P) how does the system tradeoff between availability and consistency (A and C); else (E) when the system is running as normal in the absence of partitions, how does the system tradeoff between latency (L) and consistency (C)?
i.e. P?(A|C):(L|C)
For example, Amazon’s Dynamo (and related systems like Cassandra and SimpleDB) are PA/EL in PACELC --- upon a partition, they give up consistency for availability; and under normal operation they give up consistency for lower latency. Giving up C in both parts of PACELC makes the design simpler --- once the application is configured to be able to handle inconsistencies, it makes sense to give up consistency for both availability and lower latency.
Fully ACID systems are PC/EC in PACELC. They refuse to give up consistency, and will pay the availability and latency costs to achieve it.
* Column databases (details explained) http://dbmsmusings.blogspot.ru/2010/03/distinguishing-two-major-types-of_29.html



## BigData Systems
* NO SQL RATING http://db-engines.com/en/ranking
* Yahoo! Cloud Serving Benchmark https://github.com/brianfrankcooper/YCSB
* Redis
  * Redis Overflow to Disk Alternatives http://stackoverflow.com/questions/18447380/is-there-something-like-redis-db-but-not-limited-with-ram-size
* Cassandra
  * Cassandra book https://teddyma.gitbooks.io/learncassandra/content/
  * Cassandra features in 5min (PPT) http://www.slideshare.net/patrickmcfadin/storing-time-series-data-with-apache-cassandra
  * Best practices in data modelling http://www.ebaytechblog.com/2012/07/16/cassandra-data-modeling-best-practices-part-1/ http://www.datastax.com/dev/blog/basic-rules-of-cassandra-data-modeling
  * Secondary Index Issues http://stackoverflow.com/questions/29692738/how-do-secondary-indexes-work-in-cassandra, http://www.wentnet.com/blog/?p=77
  * Node size https://www.quora.com/How-much-data-can-a-single-node-in-a-Cassandra-cluster-handle-Are-there-configuration-settings-to-set-the-data-size-limit-the-data-size-on-the-node
* Spark
  * Making big data analytics in real-time http://www.slideshare.net/anhphuoc7/making-big-data-analytics-interactive-and-realtime-15513853
  * Parse Logs on Spark https://databricks.gitbooks.io/databricks-spark-reference-applications/content/logs_analyzer/chapter1/spark.html
  * Parse Logs on Spark v2 http://www.slideshare.net/jetlore/spark-and-shark-lightningfast-analytics-over-hadoop-and-hive-data
  * 1PB Sort https://databricks.com/blog/2014/10/10/spark-petabyte-sort.html
  * Best practices http://mammothdata.com/9-tips-for-best-practices-with-spark/
  * Spark HW Requirements http://spark.apache.org/docs/latest/hardware-provisioning.html
  * Spark Streaming with Kafka http://www.michael-noll.com/blog/2014/10/01/kafka-spark-streaming-integration-example-tutorial/
  * Spark is faster than Map-Reduce https://www.quora.com/What-makes-Spark-faster-than-MapReduce
  * Spark-Cassandra integration https://www.codementor.io/data-science/tutorial/installing-cassandra-spark-linux-debian-ubuntu-14
  * Spark-Cassandra #2 http://www.datastax.com/dev/blog/zen-art-spark-maintenance 
  * Spark-Cassandra #3 http://www.slideshare.net/patrickmcfadin/apache-cassandra-apache-spark-for-time-series-data
* BlinkDB for fast probability queries for TBs of data http://blinkdb.org/
* Fast Distributed File System http://alluxio.org/documentation/v1.0.1/en/
* Mongo
  * MongoDb at Yandex (RU) https://events.yandex.ru/lib/talks/1709/
  * Mongo consistency weakness https://aphyr.com/posts/322-call-me-maybe-mongodb-stale-reads
* MemoryGrids
  * GridGain
    * DistributedMap https://apacheignite.readme.io/docs/data-grid
    * Binary Objects (alter fields directly) http://apacheignite.gridgain.org/docs/binary-marshaller
    * Code Examples https://github.com/gridgain/gridgain-advanced-examples/tree/master/src/main/java/org/gridgain/examples
  * Apache Ignite Docs https://apacheignite.readme.io/docs/
  * Hazelcast
    * Slides https://speakerdeck.com/vikgamov/vsie-chto-vy-khotieli-znat-o-in-memory-data-grids-no-boialis-sprosit-moscow-jug
  * Hazelcast vs GridGain(Ignite)
    * http://stackoverflow.com/questions/31932836/hazelcast-vs-ignite-benchmark
    * https://dzone.com/articles/comparison-gridcloud-computing
* Postgres + CitusDB https://www.citusdata.com/product/citus
    * CitusDB production case https://blog.cloudflare.com/scaling-out-postgresql-for-cloudflare-analytics-using-citusdb/
* Postgres + GreenPlum http://greenplum.org/gpdb-sandbox-tutorials/ , https://habrahabr.ru/company/tcsbank/blog/267733/
* HP Vertica
* MemSQL distributed in-memory sql with distirubted Joins http://www.memsql.com/features/
* Aerospike Key-Value low latency db http://www.aerospike.com/products/#products-community
  * Aerospike (RTB) http://www.slideshare.net/AerospikeDB/aerospike-comparing-nosql-databases-for-rtb
  * in RTB (bigger load) http://www.slideshare.net/VolhaBanadyseva/brian-bulkowski-aerospike?next_slideshow=1
  * vs Cassandra (RTB) http://www.slideshare.net/VolhaBanadyseva/tadas-pivorius-married-to-cassandra
  * vs Mongo (ads & large scale wins) http://stackoverflow.com/questions/25208914/has-anyone-worked-with-aerospike-how-does-it-compare-to-mongodb
  * vs Others (same) https://www.quora.com/Who-has-moved-to-Aerospike-from-other-NoSQL-solutions-and-why
  * vs Redis https://hasgeek.tv/miniconf/2014-redis-miniconf/899-alternatives-to-redis-while-not-compromising-on-its-speed
  * vs Redis on amazon https://lynnlangit.com/2015/01/28/lessons-learned-benchmarking-nosql-on-the-aws-cloud-aerospikedb-and-redis/
  * Aerospike in IoT https://www.youtube.com/watch?v=-br6PoVuMW8
  * Perf Test https://cloudplatform.googleblog.com/2014/12/aerospike-hits-one-million-writes-Per-Second-with-just-50-Nodes-on-Google-Compute-Engine.html
  * Java Examples https://github.com/aerospike/aerospike-client-java/tree/master/examples
* Couchbase
  * 100+ Servers in Viber (moved from Mongo-Redis) http://www.computing.co.uk/ctg/news/2330148/viber-explains-why-it-ditched-mongodb-and-redis-in-favour-of-couchbase
  * Sample test with node failures https://forums.couchbase.com/t/one-node-crash-will-cause-several-minutes-failure-of-total-cluster/639/2
  * Performance & Latency measurements http://www.slideshare.net/renatko/couchbase-performance-benchmarking
  * Docs http://developer.couchbase.com/documentation-archive
  * java sdk http://blog.couchbase.com/javasdk-2.2-dp#odm
  * Webinar - Moving from MySQL to Couchbase http://www.slideshare.net/Couchbase/moving-from-mysql-to-couchbase
  * global secondary index http://www.couchbase.com/nosql-resources/presentations/introducing-global-secondary-  
  * indexing-new-high-performance-indexing-with-couchbase-server-4.0.html
  * spring data support https://github.com/spring-projects/spring-data-couchbase
  * Implement Sub-document API in memcached https://issues.couchbase.com/browse/MB-13645
  * Sub-Document java api http://blog.couchbase.com/2016/february/subdocument-couchbase-java-sdk
  * limitations (key size etc) http://developer.couchbase.com/documentation/server/current/clustersetup/server-setup.html
  * indexes http://www.slideshare.net/Couchbase/connect-best-practicesindexing
  * top 10 ops things http://blog.couchbase.com/top-10-things-ops-sys-admin-must-know-about-couchbase
  * expiration http://developer.couchbase.com/documentation/server/current/developer-guide/expiry.html
  * strong consistency on index update http://stackoverflow.com/questions/23754467/achieve-a-strong-consistent-view
  * n1ql http://www.couchbase.com/nosql-resources/presentations/tuning-query-performance-with-n1ql-in-couchbase-server-4.0.html
  * forums https://forums.couchbase.com/
  * couchbase vs mongo http://stackoverflow.com/questions/34774685/mongodb-vs-couchbase-performance-on-single-node
  * N1QL tutorial http://query.pub.couchbase.com/tutorial/#7
  * Community VS Enterprise http://developer.couchbase.com/documentation/server/4.5/introduction/editions.html

* yandex clickhouse
  * site https://clickhouse.yandex/
  * github https://github.com/yandex/ClickHouse
  * intro (2015) https://habrahabr.ru/company/yandex/blog/273305/
  * introduction full (2016) https://habrahabr.ru/company/yandex/blog/303282/
  * tutorial (RU) https://clickhouse.yandex/reference_ru.html
  * column db intro (RU) http://ruhighload.com/post/%D0%9A%D0%BE%D0%BB%D0%BE%D0%BD%D0%BE%D1%87%D0%BD%D1%8B%D0%B5+%D0%B1%D0%B0%D0%B7%D1%8B+%D0%B4%D0%B0%D0%BD%D0%BD%D1%8B%D1%85
  * podcast on clickhouse future https://www.searchengines.ru/podkast-clickhouse.html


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

