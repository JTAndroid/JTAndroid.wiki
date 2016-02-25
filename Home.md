* Eclipse+Maven开发架构搭建
* 1 环境搭建和配置
* 一、Maven 路径设置
* 下载Maven（这里以3.2.5版本为例，下载地址），解压后将Maven的路径（如D:\apache-maven-3.2.5-bin\apache-maven-3.2.5）添加到环境变量的MAVEN_HOME字段中（没有则需要新创建一个），如下所示：
*  
* 设置完成后执行   ，如果显示如下结果则说明设置成功，如下所示：
*  

* 然后将Maven目录下的bin目录 ( %MAVEN_HOME%\bin ) 加入到环境变量Path的值中，如下所示：
*  

* 二、Android SDK 路径设置
* 将Android SDK的路径添加到环境变量的ANDROID_HOME字段中（没有则新创建一个），如下所示：
*  
* 同样需要将 Android SDK 目录下的tools目录 ( %ANDROID_HOME%\tools ) 和 platform-tools目录 ( %ANDROID_HOME%\platform-tools ) 加入到系统环境变量Path的值中，如下所示：
*  

* 三、Eclipse ( 版本是Juno ) 安装插件
* 1、M2Eclipse 插件（下载地址）
*  

* 2、m2e-android插件（下载地址）
*  

* 四、配置Eclipse中的M2Eclipse插件
*  

* 五、配置Maven仓库私服
* 文件目录：D:\apache-maven-3.2.5-bin\apache-maven-3.2.5\conf\settings.xml
* 配置方法：在<mirrors></mirrors>节点中增加如下配置
* <!--本地镜像，加入此脚本之后会自动从本地仓库下载依赖文件 -->
* <mirror>
* <id>nexus-public</id>
* 	<mirrorOf>*</mirrorOf>
* 	<url>http://192.168.101.89:8081/nexus/content/groups/public/</url>
* </mirror>
* 附：这一步的目的是：如果工程中的pom.xml指定依赖的第三方库存在于私服的Maven仓库中但本地Maven仓库中还没有，会将这些依赖文件自动同步到本地的Maven仓库中，如果工程中引用的文件没有部署到到私服的Maven仓库中，则需要将其交由运维人员并提供相应的参数部署到私服的Maven仓库中，以供项目其他人员使用，禁止引用仅存在与本地Maven仓库中的文件。
* 以下是各种类型的文件部署到Maven私服仓库中时需要提供给运维人员的参数：
* DgroupId	DartifactId	Dversion	Dpackaging	Dclassifier
* com.android.support	support-v4	22.0.0	jar	
* gintong.librarys.native	libBaiduMapSDK_v3_3_0_11	3.3.0.11	so	armeabi
* gintong.librarys.self	DynamicGrid	1.0	aar	
* 备注（参数说明）：
* DgroupId：会据此生成文件在服务器上的存放目录（可自主命名）。
* DartifactId：指定文件所在的文件夹目录（可自主命名，.SO类型文件除外，要和文件名保持一致）。
* Dversion：文件版本号（可自主指定）。
* Dpackaging：文件类型（需要和指定文件匹配）。
* Dclassifier：仅.SO文件需要增加此参数。
* 2 处理和引用Library
* Android工程中一般有三种类型的引用资源，下面分别描述了对这三种类型资源的引用和处理（假设主工程的pom.xml文件已配置完成）：
* 1、	AAR文件（包含资源文件的library工程）。
* 假设主工程中的pom.xml文件中配置了如下依赖：
* <dependency>
* <groupId>gintong.librarys.self</groupId>
* <artifactId>DynamicGrid</artifactId>
* <version>1.0</version>
* <type>aar</type>
* 	</dependency>
* 在工程目录下执行mvn clean install，命令执行完成后会发现在工程目录下生成了一个名为target目录，然后在其中还有一个名为unpacked-libs的子目录，进入到目录中就会发现所要引用的library工程，如下图所示：
*  
* 然后将此三个library工程按照正常的引用步骤添加到主工程的引用即可。
* 2、	JAR文件（可以直接使用其生成的.jar包）。
* 假设主工程中的pom.xml文件中配置了如下依赖：
* <dependency>
* <groupId>com.android.support </groupId>
* <artifactId>support-v4</artifactId>
* <version>22.0.0</version>
* </dependency>
* 本地Maven仓库中会自动同步下该文件，直接引用即可。
* 3、	SO文件（主要是一些第三方库需要使用）。
* 假设主工程中的pom.xml文件中配置了如下依赖：
* <dependency>
* <groupId>gintong.librarys.native </groupId>
* <artifactId>libBaiduMapSDK_v3_3_0_11</artifactId>
* <version>3.3.0.11</version>
* <classifier>armeabi</classifier>
* <scope>runtime</scope>
* </dependency>
* 本地Maven仓库中会自动同步下该文件，直接引用即可。
* 3 配置主工程
* 覆盖Application基类中的attachBaseContext(Context base)方法，在其中加入MultiDex.install(base)方法，使工程支持MultiDex。
* 编译时可能出现的问题
* 1、.9图片资源文件格式不正确。有些.9的图片可能不标准，比如没有设置内容展示区或缩放区（四边都要设置）。
* 2、某些Java文件会提示非法字符的错误。如果是warning则可以直接忽略，否则如果是error的话则需要修复，可以将此文件保存为 “ UTF-8 无BOM编码格式” 的文件。
* 3、.so文件命名问题。.so文件添加到Maven仓库中时需要和原有的名字保持一致（主仓库中设置时需要注意即可）。
* 4、编译过程中提示ClassNotFound的问题。排除多重内部类定义时的问题。
* 5、MainDexList.txt中的类需要包括所有App.onCreate()函数中所需要的类。可以根据运行时提示的错误将缺失的类添加到MainDexList.txt中。
* 6、pom.xml可参考主工程。
* 使用Eclipse Maven的优点
* 1 自定义打包过程，如打多个渠道包和MultiDex打包，解决65536的问题。
* 2 便于将工程进行拆分，支持开放平台的需求。
