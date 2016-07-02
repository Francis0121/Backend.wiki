### 알아야할 3가지 개념

#### 1. 상속 (inheritance)
- 메이븐에서 모든 설정 파일은 최상위 POM을 상속한다.
- 부모 POM 파일의 <pakaging/> 타입을 pom으로 설정해야 한다.

```xml
<!-- Parent POM-->
...
<groupId>me.ppangya</groupId>
<artifactId>wiki</artifactId>
<packaging>pom</packaging> 
<version>1.0.0</version>
...
```

```xml
<!-- Child POM -->
...
<parent>
    <groupId>me.ppanya</groupId>
    <artifactId>wiki</artifactId>
    <version>1.0.0</version>
</parent>

<groupId>me.ppanya.wiki</groupId>
<artifactId>framework</artifactId>
<version>1.0.0</version>
...
```

#### 2. 집합 (aggregation)
- 하나의 프로젝트가 여러 모듈로 분리될 경우 모듈 간에 의존 관계가 발생하므로 빌드를 모듈별로 진행할 경우 빌드가 실패할 가능성이 높다.
- 각 모듈은 하나의 프로젝트로 같이 발전하기 때문에 한 번에 빌드할 필요가 있다.

```xml
<!-- Parent POM-->
...
<groupId>me.ppangya</groupId>
<artifactId>wiki</artifactId>
<packaging>pom</packaging> 
<version>1.0.0</version>

<modules>
    <module>framework</module>
    <module>rest-api</module>
</modules>
...
```


#### 3. 의존관계 (dependency)
- 하나의 프로젝트를 여러 모듈로 분리할 경우 각 모듈 사이에 의존 관계가 발생한다.
- Framwork에 Rest-api가 의존함으로 Rest-api 프로젝트에 framework Dependency를 연결한다.

```xml
<!-- PPanya Framework-->
<dependency>
    <groupId>me.ppanya.wiki</groupId>
    <artifactId>framework</artifactId>
    <version>1.0.0</version>
</dependency>
```


