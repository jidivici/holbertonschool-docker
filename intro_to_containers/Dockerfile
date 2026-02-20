FROM alpine:latest
RUN apk add --no-cache curl wget
COPY message.txt /message.txt
CMD ["cat", "/message.txt"]