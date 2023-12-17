# debug
./mvnw -U -s ~/.m2/defaultsettings.xml spring-boot:run -Dspring-boot.run.jvmArguments="-Xdebug -Xnoagent -Xrunjdwp:transport=dt_socket,server=y,address=5005,suspend=n"
# run
./mvnw -U -s ~/.m2/defaultsettings.xml spring-boot:run