FROM nginx:alpine

RUN adduser -S nginxuser

COPY nginx.conf /etc/nginx/nginx.conf

RUN chown -R nginxuser /var/cache/nginx /var/run /usr/share/nginx/html /run

USER nginxuser

EXPOSE 8080

VOLUME /usr/share/nginx/html

CMD ["/bin/sh", "-c", "echo 'Let’s Go' && nginx -g 'daemon off;'"]

