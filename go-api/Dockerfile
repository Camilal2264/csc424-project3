FROM golang:1.22-alpine AS builder
WORKDIR /src

COPY go.mod .
RUN go mod download

COPY . .
RUN CGO_ENABLED=0 go build -o /app/go-api .

FROM alpine:3.20
WORKDIR /app

COPY --from=builder /app/go-api .

EXPOSE 9090

ENTRYPOINT ["./go-api"]
