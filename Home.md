                                          ____部署Tomcat服务____
部署服务端环境:
1>先安装JDK,tomcat会自动将jsp里面的java程序部分提取出来,如果不装JDK，jsp程序就无法编译.
如:yum -y install  java-1.8.0-openjdk
2>下载Tomcat源码包,tar -xf进行解压,我是习惯性的把Tomcat的解压完成的文件放到/usr/local/文件下.
以下是Tomcat软件的目录:
bin/               //主程序目录
lib/               //库文件目录
logs               //日志目录  
temp/              //临时目录
work/              //自动编译目录jsp代码转换servlet
conf/              //配置文件目录
webapps/           //页面目录
3>启动Tomcat---/usr/local/tomcat/bin/startup.sh
4>服务器验证:netstat -atnup | grep java,确认默认8080,8009,8005三个默认端口处于开启端口.
注意:8005端口启动较慢,需读取/dev/random下大量的随机数据,可以在/dev目录下的urandom替换random(非必须操作)
如:ln -s /dev/urandom  /dev/random

客户端检测:firefox http://192.168.XX.XX:8080(用浏览器访问服务端的IP地址,端口8080)