В этой статье будет рассмотрен процесс деплоя war-архива приложения на хостинг OpenShift.

1. Создать на OpenShift приложение `Tomcat 7 (JBoss EWS 2.0)`

2. Сделать `git clone` приложения (ссылку на репозиторий можно узнать в веб-консоли)

3. Зайти в папку `webapps` и установить приложение `Tomcat manager`
    ```
    wget -O tomcat.tar.gz http://apache.volia.net/tomcat/tomcat-7/v7.0.65/bin/apache-tomcat-7.0.65.tar.gz
    tar -xzvf tomcat.tar.gz
    cp -avr apache-tomcat-7.0.65/webapps/manager manager
    rm -rf apache-tomcat-7.0.65
    rm tomcat.tar.gz
    ```

4. В файле `.openshift/conf/tomcat-users.xml` в `<tomcat-users>` добавить
    ```
    <role rolename="manager-gui"/>
    <role rolename="manager-script"/>
    <user username="TOMCAT_USER" password="TOMCAT_PASSWORD" roles="manager-gui, manager-script"/>
    ```

5. Сделать `git push`

6. Теперь можно с удаленного сервера деплоить war-архив:
    ```
    curl -T "FlowerExpert.war" "http://TOMCAT_USER:TOMCAT_PASSWORD@example.com/manager/text/deploy?path=/&update=true"
    ```