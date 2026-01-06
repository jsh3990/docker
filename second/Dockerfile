# 베이스 이미지
FROM eclipse-temurin:17-jdk

# 라벨 -> 컨테이너 inspect명령문으로 확인이 가능함
LABEL creator=coding404

# 실행시킬 명령문
RUN mkdir /home/app

# cd /home/app 폴더안으로 작업폴더를 변경
WORKDIR /home/app

# 실맹시킬 명령문
RUN touch hello.txt

# 현재 빌드된 파일을 컨테이너로 복사
COPY spring-myweb-0.0.1-SNAPSHOT.jar ./app.jar

# java -jar는 고정으로 사용하고 디폴트로 app.jar를 시킴
# CMD명령문은 run시킬때 매개값으로 변경시킬 수 있음.
ENTRYPOINT ["java", "-jar"]
CMD ["app.jar"]






