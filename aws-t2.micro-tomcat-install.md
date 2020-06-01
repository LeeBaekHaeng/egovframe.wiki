AMI ID
RHEL-8.2.0_HVM-20200423-x86_64-0-Hourly2-GP2 (ami-0a54aef4ef3b5f881)

인스턴스 유형
t2.micro

# Tomcat 9 Software Downloads
* https://tomcat.apache.org/download-90.cgi
* tar.gz
* http://apache.tt.co.kr/tomcat/tomcat-9/v9.0.35/bin/apache-tomcat-9.0.35.tar.gz
* apache-tomcat-9.0.35.tar.gz

## /home/ec2-user

cd /  
sudo mkdir GOD  
sudo chown -R ec2-user:ec2-user GOD  

cd GOD  
curl http://apache.tt.co.kr/tomcat/tomcat-9/v9.0.35/bin/apache-tomcat-9.0.35.tar.gz > apache-tomcat-9.0.35.tar.gz  
tar xvf apache-tomcat-9.0.35.tar.gz  

cd apache-tomcat-9.0.35/bin  
./startup.sh  

Neither the JAVA_HOME nor the JRE_HOME environment variable is defined  
At least one of these environment variable is needed to run this program  

### OpenJDK install
cd /GOD  
curl https://download.java.net/openjdk/jdk8u41/ri/openjdk-8u41-b04-linux-x64-14_jan_2020.tar.gz > openjdk-8u41-b04-linux-x64-14_jan_2020.tar.gz  
tar xvf openjdk-8u41-b04-linux-x64-14_jan_2020.tar.gz  

/GOD/java-se-8u41-ri  

cd /GOD/apache-tomcat-9.0.35/bin  
cp catalina.sh catalina.sh.200602  
export JAVA_HOME=/GOD/java-se-8u41-ri  

./startup.sh

tail -f /GOD/apache-tomcat-9.0.35/logs/catalina.out  

http://localhost:8080/
