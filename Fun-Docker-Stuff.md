

git clone https://github.com/learn-spring-fast/roshambo-web.git

git clone https://github.com/learn-spring-fast/roshambo-rest.git


## Docker!!!

sudo docker build -t cams-rps-service .


sudo docker ps -a

sudo docker images

sudo docker run -p 8085:8080 -t rps/roshambo

sudo docker ps -a

docker login --username=jheguevara --email=dockerhub@mcnz.com 851

docker tag **??a70e7b4f9e4d?? **jheguevara/?cams?-rps-web:first

docker push jheguevara/rps-web:first