FROM golang:1.18-alpine

ENV APP_PORT=8080
ENV APP_DATA=/logs

RUN mkdir ${APP_DATA}
WORKDIR /app
COPY main.go .

EXPOSE ${APP_PORT}
VOLUME ${APP_DATA}

CMD go run /app/main.go