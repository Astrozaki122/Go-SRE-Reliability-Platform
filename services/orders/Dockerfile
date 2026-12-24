FROM golang:1.26-alpine AS builder

WORKDIR /app

COPY go.mod go.sum ./
RUN go mod download

COPY services/orders/ ./services/orders/

RUN CGO_ENABLED=0 GOOS=linux go build -o orders ./services/orders

FROM alpine:3.21

WORKDIR /app

COPY --from=builder /app/orders .

EXPOSE 8082

USER 10001

ENTRYPOINT ["./orders"]