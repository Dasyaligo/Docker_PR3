FROM eclipse-temurin:11-jre-focal

RUN apt-get update && \
    apt-get install -y \
        libxext6 \
        libxrender1 \
        libxtst6 \
        libxi6 \
        libfreetype6 \
        fontconfig \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

COPY calc.jar /app/calc.jar


ENV DISPLAY=host.docker.internal:0

CMD ["java", "-Djava.awt.headless=false", "-jar", "calc.jar"]