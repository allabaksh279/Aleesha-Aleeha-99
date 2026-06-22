FROM ubuntu:24.04
LABEL author="allabakshu"
LABEL Project="classroom"
RUN apt update && \
    apt install openjdk-17-jdk -y

ADD https://templatemo.com/tm-zip-files-2020/templatemo_613_frost_bakery.zip /templatemo_613_frost_bakery.zip
EXPOSE 8080
CMD [ "Java", "-jar", "https://templatemo.com/tm-zip-files-2020/templatemo_613_frost_bakery.zip" ]
