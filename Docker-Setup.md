* Here are the commands to install docker on your docker machine. 

* Update list of packages

$sudo apt update

* Install prerequisite packages

$sudo apt install apt-transport-https ca-certificates curl software-properties-common

* Add GPG key

$curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

* Add repo to APT sources

$sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"

* Update package database with Docker

$sudo apt update

$apt-cache policy docker-ce

$sudo apt install docker-ce

$sudo systemctl status docker

* Add docker user

$sudo usermod -aG docker ${USER}

* Options available to specific command

$docker docker-subcommand --help

* How to work with docker images

$docker run hello-world

* Search for images on the Hub

$docker search ubuntu

* Pull images

$docker pull ubuntu

* You can see if it was a success by running the following command

$docker images 

* Manage docker container

$docker ps

$docker start

$docker stop

* Commit changes

$docker commit -m "What you did to the image" -a "Author Name" container_id repository/new_image_name

* Push image to repository

$docker login -u docker-registry-username

$docker push docker-registry-username/docker-image-name