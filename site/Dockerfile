FROM nginx:alpine

LABEL maintainer="your.name@example.com"
LABEL description="Static HTML website"

RUN rm -rf /usr/share/nginx/html/*

COPY index.html about.html contact.html frog.html /usr/share/nginx/html/

EXPOSE 80

HEALTHCHECK --interval=30s --timeout=3s \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1

