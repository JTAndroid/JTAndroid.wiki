
* 查看签名信息
* 1、查看keystor****1. e的信息
* Keytool –list –ke* ystore android.keystore
* 2、查看apk的签名信息
* jarsigner -verify -verbose -certs gintong.apk
* 3、打包（是否正式签名，测试包启动后可以通过DDMS调试，默认使用debug签名）
* mvn package <-Prelease >
* 4、打包（是否正式签名）、部署并运行
* mvn package <-Prelease> android:deploy android:run
* *** 4.1、打包、重新部署并运行**
* *** mvn package <-Prelease> android:redeploy android:run**
* *** 4.2、不打包，直接部署并运行**
* *** mvn android:deploy android:run**
* *** 4.3、不打包，直接重新部署并运行**
* *** mvn android:redeploy android:run**
* 注：如果需要将产生的log信息输出到文件，则在命令后添加>D:\log.txt参数
