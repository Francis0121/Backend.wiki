### Aspectj **vs** Spring AOP

Aspectj : Compile-time weaving
Spring AOP : Runtime weaving

[[Pdf] Two AOP implementations: AspectJ and Spring](http://cserg0.site.uottawa.ca/seg/pub/CSI5112/LujanAndFei/lujan_fei_aop_comparison.pdf)

[[Link] aspectj vs proxy](http://stackoverflow.com/questions/1606559/spring-aop-vs-aspectj)

### org.junit **vs** junit.framework

 The junit.framework.Test package is the legacy namespace used with Junit v3 and older versions of Java that do not support annotations. org.junit.Test is the new namespace used by JUnit v4 and requires Java v1.5 or later for its annotations.

 [[Link] org.junit vs junit.framwork](http://stackoverflow.com/questions/18887277/difference-between-org-junit-test-and-junit-framework-test-packages)

### Log ( Slf4j and Logback )

[1]. Add Slf4j maven dependency
```xml
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>slf4j-api</artifactId>
    <version>1.7.21</version>
</dependency>
```
[2]. Replace from 'System.out.println' to 'logger.debug'
```java
private static final Logger logger = LoggerFactory.getLogger(RootApplicationConfigTest.class);

...
logger.info(String.valueOf(date));
...

```
[3]. Occur Error
```
SLF4J: Failed to load class "org.slf4j.impl.StaticLoggerBinder".
SLF4J: Defaulting to no-operation (NOP) logger implementation
SLF4J: See http://www.slf4j.org/codes.html#StaticLoggerBinder for further details.
```
[4]. Add Logback Library [[Homepage] Logback](http://logback.qos.ch/)

```xml
<dependency>
    <groupId>ch.qos.logback</groupId>
    <artifactId>logback-classic</artifactId>
    <version>1.1.7</version>
</dependency>
```
* [[Link]Introduce Logback(kor)] (https://sonegy.wordpress.com/category/logback/)

Logback setting File. 

1. logback.groovy
2. logback-test.xml
3. logback.xml
4. **BasicConfiguration**

```
15:11:35.777 [main] INFO me.ppangya.wiki.framework.config.RootApplicationConfigTest - Wed Apr 13 15:11:35 KST 2016
```
[5] Add logback.groovy File

I choose grovy setting file at my project. So I add `logback.groovy` file. And add groovy maven dependency in my project.

* [[Link]Default groovy setting(kor)] (http://kwonnam.pe.kr/wiki/java/logback)

```xml
<dependency>
    <groupId>org.codehaus.groovy</groupId>
    <artifactId>groovy-all</artifactId>
    <version>${org.codehaus.groovy.version}</version>
</dependency>
```

logback.groovy
```groovy
appender('console', ConsoleAppender) {
    encoder(PatternLayoutEncoder) {
        pattern = "[%-5level%d{yyyy-MM-dd HH:mm:ss}]-[%thread] %logger - %msg%n"
    }
}
root(INFO, ['console'])
```

[6] Add Spring logger Bridge
If you want see all log from the spring, add jcl-over-slf4j libraray.
```xml
<dependency>
    <groupId>org.slf4j</groupId>
    <artifactId>jcl-over-slf4j</artifactId>
    <version>${org.slf4j.version}</version>
</dependency>
```
And Remove Common-logging dependency
```xml
<dependency>
    <groupId>org.springframework</groupId>
    <artifactId>spring-context</artifactId>
    <version>${org.springframework.version}</version>
    <exclusions>
        <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
```