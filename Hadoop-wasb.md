1. Azure Marketplace에서 Hadoop VM presented by Bitnami 생성하기
2. 참조 : https://docs.bitnami.com/virtual-machine/apps/hadoop/
3. Microsoft Azure Storage SDK for Java 설치
   * https://github.com/Azure/azure-storage-java
   * Option 2: Source Via Git으로 설치
   * (1) git 설치
   * (2) git clone git://github.com/Azure/azure-storage-java.git
   * (3) cd ./azure-storage-java/microsoft-azure-storage 
   * (4) sudo apt-get update
   * (5) sudo apt-get install maven & sudo apt-get install maven2
   * (6) cd ./azure-storage-java
   * (7) sudo ln -s /opt/bitnami/java/lib /opt/bitnami/lib (컴파일 에러 방지)
   * (7) mvn compile 
3. /opt/bitnami/hadoop/etc/hadoop/core-site.xml 파일 수정
4. /opt/bitnami/hadoop/share/hadoop/tools/lib
5. http://beadooper.com/?p=409
6. sudo /opt/bitnami/ctlscript.sh restart (restart)