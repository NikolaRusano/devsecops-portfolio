FROM alpine:3.20
RUN apk update&& apk upgrade --no-cache && \ 
   addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
CMD ["sh", "-c", "echo Running securely as $(whoami) && sleep 5"]
