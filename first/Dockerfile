# 이 도커파일의 베이스로 할 이미지를 지정.
FROM adoptopenjdk/openjdk11

# COPY는 현재의 폴더의 Hello.java파일을 이미지 안에 / 경로로 복사
COPY Hello.java /

# 1번 실행하고 싶은 명령문을 작성함
RUN javac Hello.java

# 컨테이너가 실행되기 전에 최종적으로 동작할 명령문을 작성
# 비슷한 명령문으로 CMD도 있음
ENTRYPOINT ["java", "Hello"]
ENTRYPOINT ["tail", "-f", "/dev/null"]


