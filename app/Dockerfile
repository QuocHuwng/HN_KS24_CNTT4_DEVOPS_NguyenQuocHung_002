FROM eclipse-temurin:17-jdk-alpine AS builder
WORKDIR /workspace

COPY gradlew settings.gradle build.gradle ./
COPY gradle ./gradle
COPY src ./src
RUN chmod +x gradlew && ./gradlew bootJar --no-daemon

RUN jlink \
    --add-modules java.base,java.logging,java.xml,java.sql,java.naming,java.desktop,java.management,java.security.jgss,java.instrument,java.net.http,jdk.unsupported,jdk.crypto.ec \
    --strip-debug \
    --no-man-pages \
    --no-header-files \
    --compress=2 \
    --output /jre

FROM alpine:3.20
WORKDIR /app

RUN addgroup -S shop && adduser -S -G shop shop

ENV JAVA_HOME=/opt/jre
ENV PATH="${JAVA_HOME}/bin:${PATH}"

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

COPY --from=builder /jre /opt/jre
COPY --from=builder --chown=shop:shop /workspace/build/libs/shoplite.jar /app/shoplite.jar

USER shop
EXPOSE 8080

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]