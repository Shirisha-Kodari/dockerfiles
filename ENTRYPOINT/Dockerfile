FROM almalinux:9
#CMD ["ping","google.com"]
CMD ["google.com"]
ENTRYPOINT ["ping"]




# FROM nginx
# CMD ["echo", "Hello from CMD"]

# -->we can replace CMD command 
# docker run myimage
# output:
# Hello from CMD

# override CMD 
# -------------
# docker run myimage echo "Hi"
# output: hi 
# -->CMD is replaced 

# CMD = default command
# Runs when container starts
# Can be overridden easily


# FROM nginx
# ENTRYPOINT ["echo", "Hello from ENTRYPOINT"]

# docker run image 
# output:
# hello from ENTRYPOINT 
# try to overide:
# docker run myimage echo "hello" 
# output: hello from ENTRYPOINT echo hello 

# -->we can not override 
# ->if toy try to override it will append means add extra arguments 
# ->we doesnot replace 
# ->fixed ecution 

# FROM ubuntu
# ENTRYPOINT ["echo"]
# CMD ["Hello World"]

# we use both we can get best results 
# docker run myimage 
# output: echo hello world 

# we can overide values 
# ex: docker run myimage echo "hi this hello-world"
# and also echo "hello this is facebook.com "

