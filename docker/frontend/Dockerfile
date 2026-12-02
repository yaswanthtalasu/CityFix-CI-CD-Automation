FROM nginx:stable-alpine

COPY docker/frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY docker/frontend/app/ /usr/share/nginx/html/

EXPOSE 80
