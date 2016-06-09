好吧其实我没怎么用。。。Maven是一个基于Java平台的项目构建工具
http://maven.apache.org/guides/getting-started/maven-in-five-minutes.html
Maven是由早期为Jakarta Turbine定制的构建工具发展而来的，现在成为了一个独立的软件项目管理工具。Maven的优点：

1）Maven抽象了一个完整的构建生命周期模型，帮助我们标准化构建过程，比如：编译，测试，打包等。这使得Maven成为一款优秀的构建工具。

2）Maven不仅仅是构建工具，还是一个依赖管理工具和项目信息管理工具。Maven提供了中央仓库，通过一个坐标，可以自动下载类库并解决依赖问题。此外，Maven对于项目目录结构、测试用例命名方式都有既定的规则，只要遵循这些成熟的规则，在项目间切换的时候就免去了额外的学习成本，可以说是约定优于配置。

Maven是一个Java工具，所以你的电脑上必须安装了java。( 可在命令行键入java -version查看)

### POM文件
pom.xml文件是一个Maven项目的核心配置文件，该配置文件包含了大部分的构建一个项目所需要的信息。POM比较庞大而且比较复杂，但是即使没有完全理解，我们也能够有效地使用它。

### 常用maven工具
Maven常用命令： 
1. 创建Maven的普通java项目： 
   mvn archetype:create 
   -DgroupId=packageName 
   -DartifactId=projectName  
2. 创建Maven的Web项目：   
    mvn archetype:create 
    -DgroupId=packageName    
    -DartifactId=webappName 
    -DarchetypeArtifactId=maven-archetype-webapp    
3. 编译源代码： mvn compile 
4. 编译测试代码：mvn test-compile    
5. 运行测试：mvn test   
6. 产生site：mvn site   
7. 打包：mvn package   
8. 在本地Repository中安装jar：mvn install 
9. 清除产生的项目：mvn clean   
10. 生成eclipse项目：mvn eclipse:eclipse  
11. 生成idea项目：mvn idea:idea  
12. 组合使用goal命令，如只打包不测试：mvn -Dtest package   
13. 编译测试的内容：mvn test-compile  
14. 只打jar包: mvn jar:jar  
15. 只测试而不编译，也不测试编译：mvn test -skipping compile -skipping test-compile 
      ( -skipping 的灵活运用，当然也可以用于其他组合命令)  
16. 清除eclipse的一些系统设置:mvn eclipse:clean  

ps： 

一般使用情况是这样，首先通过cvs或svn下载代码到本机，然后执行mvn eclipse:eclipse生成ecllipse项目文件，然后导入到eclipse就行了；修改代码后执行mvn compile或mvn test检验，也可以下载eclipse的maven插件。 

mvn -version/-v  显示版本信息 
mvn archetype:generate        创建mvn项目 
mvn archetype:create -DgroupId=com.oreilly -DartifactId=my-app   创建mvn项目 

mvn package            生成target目录，编译、测试代码，生成测试报告，生成jar/war文件 
mvn jetty:run            运行项目于jetty上, 
mvn compile                    编译 
mvn test                    编译并测试 
mvn clean                    清空生成的文件 
mvn site                    生成项目相关信息的网站 
mvn -Dwtpversion=1.0 eclipse:eclipse        生成Wtp插件的Web项目 
mvn -Dwtpversion=1.0 eclipse:clean        清除Eclipse项目的配置信息(Web项目) 
mvn eclipse:eclipse                将项目转化为Eclipse项目 

在应用程序用使用多个存储库 
```
<repositories>    
    <repository>      
        <id>Ibiblio</id>      
        <name>Ibiblio</name>      
        <url>http://www.ibiblio.org/maven/</url>    
    </repository>    
    <repository>      
        <id>PlanetMirror</id>      
        <name>Planet Mirror</name>      
        <url>http://public.planetmirror.com/pub/maven/</url>    
    </repository>  
</repositories> 
```

如果多个module有依赖的关系，依次编译
```
<module>../yyy</module>
<module>../xxxx</module>
<module>../zzzz</module>
```