

測試 remote debug to springboot container 遇到的問題 <br />
https://www.jetbrains.com/help/idea/run-and-debug-a-spring-boot-application-using-docker-compose.html


設定本地端環境變數<br />
    1. MAVEN_HOME : apache-maven-3.6.3<br />
    2. JAVA_HOME :  jdk1.8<br />


問題一.  mvn package 報錯 , 無法更新pom檔<br />


```
      POM 檔增加 REPOSIROY 設定    
      <pluginRepositories>
        <pluginRepository>
            <id>repository.spring.release</id>
            <name>Spring GA Repository</name>
            <url>https://repo.spring.io/plugins-release/</url>
        </pluginRepository>
      </pluginRepositories>
```

![POM 檔設定](https://github.com/umindux/resource/blob/main/pom2020-12-17_11-41-34.png)



問題二. remote debug 到 spring boot container 報錯<br />
      
      Unable to open debugger port (localhost:8787): java.io.IOException “handshake failed - connection prematurally closed

      sol:docker-compose-debug.yml 開啟 jvm remote debuger 端口的環境變數, 並將端口expose在container 外

```
      開啟 jvm remote debuger 端口的環境變數
      environment:
      - JAVA_TOOL_OPTIONS=-agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=5005

```

```
     將端口expose在container 外
     app:
      build:
       context: .
       dockerfile: Dockerfile_debug
       ports:
         - "18080:8080"
         - "5005:5005"
```
![docker-compose-debug](https://github.com/umindux/resource/blob/main/2020-12-17_10-28-39.png)


問題三. intellij remote debug 介面設定

```  
     Run/Debug configuration:
     -> localhost 設定: * , port 端口指定 5005
     Docker configuration:
     -> custom command: java -agentlib:jdwp=transport=dt_socket,server=y,suspend=y,address=*:5005 -Djava.security.egd=file:/dev/./urandom -jar /project/target/demo-0.0.1-SNAPSHOT.jar 
      
```

![run/debug  gui](https://github.com/umindux/resource/blob/main/run_debug_2020-12-17_15-12-42.png)

![configure docker](https://github.com/umindux/resource/blob/main/configu_docker_2020-12-17_15-12-51.png)








