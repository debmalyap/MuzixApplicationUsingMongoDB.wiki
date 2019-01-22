1)Add this into Dockerfile:-
FROM openjdk:11.0-jdk

ADD ./target/MuzixApplication-0.0.1-SNAPSHOT.jar /muzix/app/MuzixApplication-0.0.1-SNAPSHOT.jar

WORKDIR muzix/app

ENTRYPOINT ["java", "-jar", "MuzixApplication-0.0.1-SNAPSHOT.jar"]

2)Add this into application.properties:-
spring.data.mongodb.uri=mongodb://172.23.239.62:27017/testdb (put your own ip address)


3)sudo docker images


4)sudo docker run -d mongo:3.4-jessie

5)sudo docker ps

6)sudo docker run -p 27017:27017 -v /data/db:/data/db -d mongo:3.4-jessie

7)sudo docker logs container_name

8) sudo docker ps -a

9)sudo docker build -t muzuxapp:1.0.3 .

10)sudo docker run -p 8989:8876 -d muzuxapp:1.0.3

11)sudo docker images

12)sudo docker ps

13)sudo docker logs blissful_lovelace (blissful_lovelace is your container's name)

14)sudo docker login

15)sudo docker push sankhadeb24/muzuxapp:1.0.3

16)sudo docker login

17)sudo docker build -t sankhadeb24/muzuxapp:2.0.1 .(user have to changed the tag-name, i.e the version)

18)sudo docker login

19)sudo docker push sankhadeb24/muzuxapp:2.0.1








