FROM golang:1.18-alpine

RUN apk --no-cache add curl
WORKDIR /app
COPY main.go .

EXPOSE 8080

CMD go run /app/main.go