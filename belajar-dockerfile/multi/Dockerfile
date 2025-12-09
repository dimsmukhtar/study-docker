FROM golang:1.18-alpine as builder

WORKDIR /app
COPY main.go .
RUN go build -0 /app/main/ main.go

FROM dimsmukhtar/learn:alpine-3

WORKDIR /app
COPY --from=builder /app/main ./
CMD /app/main