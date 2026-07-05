FROM nginx:alpine

RUN chmod -R 777 /var/cache/nginx /var/run /var/log/nginx && \
    chown -R nginx:0 /usr/share/nginx/html && \
    chmod -R g+rwX /usr/share/nginx/html

COPY index.html style.css /usr/share/nginx/html/

RUN sed -i 's/listen\s*80;/listen 8080;/g' /etc/nginx/conf.d/default.conf

EXPOSE 8080
USER nginx
