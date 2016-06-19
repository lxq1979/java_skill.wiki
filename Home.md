java linux控制台运行jar包中指定类


java linux控制台运行jar包中指定类 (2015-04-23 13:25:05)转载▼
标签： it 	分类： java
步骤：
1. 将程序打成jar包并上传；将程序所需jar包上传到指定路径，如下/cpic/p13/AD/lib；
2. 编写脚本文件，并上传服务器：
脚本实例例如：
#（1）指定jar包路径
JARS_PATH=/cpic/p13/AD/lib
 
#（2）如下是运行jar包所需的支持jar，需手动引入，否则无法运行；注意执行jar包放在最后如ADServices_now.jar 
REC_CLASSPATH=.:$CLASSPATH:$JARS_PATH/ojdbc14-10.2.0.2.0.jar:$JARS_PATH/log4j-1.2.14.jar:$JARS_PATH/commons-logging-1.0.4.jar:$JARS_PATH/servlet-api-2.3.jar:$JARS_PATH/servlet-api-2.5-6.1.2rc0.jar:$JARS_PATH/log4j-1.2.14.jar:$JARS_PATH/commons-logging-1.0.4.jar:ADServices_now.jar 
 
#（3）在jdk路径（/usr/java/jdk1.5.0_17/bin/java）下运行TransOrganization.java 默认查找main（）方法
/usr/java/jdk1.5.0_17/bin/java -cp $REC_CLASSPATH  com.cpic.www.ad.service.TransOrganization
 
3. 通过sh.*.sh运行脚本，等待执行结束。