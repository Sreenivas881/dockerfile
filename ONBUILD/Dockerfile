FROM amazonlinux:2023
RUN dnf install nginx -y
RUN rm -rf /usr/share/nginx/html/*
ONBUILD COPY src /usr/share/nginx/html/
CMD ["nginx","-g", "daemon off;"]