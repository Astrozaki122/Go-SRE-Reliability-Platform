FROM golang:1.26-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY services/api/ ./services/api/

RUN CGO_ENABLED=0 GOOS=linux go build -o api ./services/api

FROM alpine:3.21

WORKDIR /app

COPY --from=builder /app/api .

EXPOSE 8081

USER 10001

ENTRYPOINT ["./api"]
