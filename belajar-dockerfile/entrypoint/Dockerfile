FROM golang:1.18-alpine

WORKDIR /app
COPY main.go .

EXPOSE 8080

ENTRYPOINT ["go", "run"]
CMD ["/app/main.go"]