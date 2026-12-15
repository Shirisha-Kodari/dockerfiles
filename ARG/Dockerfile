
FROM almalinux:9

ARG trainer="chaithanya"
ARG course="devops"
ARG duration="1200hrs"

ENV trainer=${trainer} \
    course=${course} \
    duration=${duration}

CMD ["sleep", "1000"]


# ARG VARIABLES
# FROM almalinux:9

# ARG trainer="chaithanya" \ 
#     course="devops" \
#     duration="1200hrs"

# RUN echo "Hi, course is: ${course}, duration is: ${duration}, trainer is: ${trainer}"


# CMD ["sleep", "1000"]












# ARG version
# FROM almalinux:${version:-9}
# ENV course="devops" \
#     duration="120hrs"
# ARG trainer="sivakumar"
# ENV trainer=$trainer
# RUN echo "Hi, Course is: ${course}, duration is: ${duration}, trainer is: ${trainer}, version: ${version}"
# CMD ["sleep", "1000"]




#ARG VERSION=1.0
#FROM nginx:${VERSION}
#-->docker build -t myapp --build-arg VERSION=latest .

# # Step 1: define ARG
#----------------------
# ARG APP_VERSION=1.0

# # Step 2: use ARG in ENV
#------------------------------
# ENV APP_VERSION=${APP_VERSION}

# # Step 3: base image
#----------------------
# FROM nginx

# # Step 4: print value
# CMD ["sh", "-c", "echo Version is $APP_VERSION"]


#-->docker build -t myapp --build-arg APP_VERSION=2.0 .

# # ARG should be defined before FROM if used there
# ARG VERSION=9
# FROM almalinux:${VERSION}

# # Environment variables
# ENV course="devsecops" \
#     duration="160hrs" \
#     tools="terraform,ansible,docker"

# # Build argument
# ARG trainer=charan

# # Use ARG in ENV
# ENV trainer=${trainer}

# # Run command
# RUN echo "Hello course is: ${course}, duration is: ${duration}, trainer is: ${trainer}"

# # Default command
# CMD ["sleep", "1000"]