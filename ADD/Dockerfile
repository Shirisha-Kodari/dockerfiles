
FROM almanlinux:3.1
RUN  dnf install nginx -y 
CMD ["nginx", "-g", "daemon off;"]


# FROM almalinux:9
# RUN dnf install nginx -y
# RUN rm -rf /usr/share/nginx/html/index.html # remove default nignix page 
# CMD ["nginx", "-g", "daemon off;"]




#- docker build – Build an image.
#- -t mynginx – Give image name mynginx.
#- . – Use current directory as build context.