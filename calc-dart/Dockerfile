FROM dart:3.3-sdk AS builder

WORKDIR /app

COPY calc.dart .

RUN dart compile exe calc.dart -o calc_app

FROM alpine:3.19

LABEL maintainer="your.name@example.com"

WORKDIR /app

RUN apk add --no-cache libc6-compat

COPY --from=builder /app/calc_app .

RUN chmod +x calc_app

RUN addgroup -g 1000 appgroup && \
    adduser -u 1000 -G appgroup -D appuser && \
    chown -R appuser:appgroup /app

USER appuser

CMD ["./calc_app"]