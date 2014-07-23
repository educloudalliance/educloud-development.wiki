Here you'll find information about how to get involved and get your hands dirty. 

We use Vagrant and Ansible for setting up development environments for all services separately. 
* Each of the service uses APIs for communication. 
* Each service and API for it are in the same server, normally "domain.xx/api/" and 
* APIs are build on top of Django REST framework
* API documentation and sandbox implemented via Swagger  
* We use shared database server. 
* Versions: Vagrant x.x,  
* Vagrant + ansible tested on Ubuntu 12.04

## EduCloud Database server 
How to use Vagrant script here...

Logic something like:
* Should get the code from Github [repo path here]
* Check if database server is up already, if not start mysql and other servers needed
* Create databases and fill with sample data, database dump in Github 


## Basaar service and API 
How to use Vagrant script here...

Logic something like:
* Should get the code from Github [repo path here]
* Check if database server is up already, if not, suspend this process, download the database script first and run it, then continue with this one.  
* Service available from http://localhost/basaar
* API available from http://localhost/api
* API docs available from http://localhost/basaar/docs

## Kysy service and API
How to use Vagrant script here...

* Should get the code from Github [repo path here]
* Check if database server is up already, if not, suspend this process, download the database script first and run it, then continue with this one.  
* Service available from http://localhost/kysy
* API available from http://localhost/api
* API docs available from http://localhost/basaar/docs

## Committing code
After you have fooled around with the services and begin to implement new features in it, it's probably a good idea to get familiar with the contribution process. Read more about the process [from here](https://github.com/koulutuksenpilvivayla/pilvivayla-development/wiki/Adding-new-feature#github-feature-workflow). 

## Use Docker and testing
* use Docker http://tonyhb.com/unsuck-your-vagrant-developing-in-one-vm-with-vagrant-and-docker
* One VM, all services inside it still isolated in own containers
* We will go to Jenkins, http://blog.buddycloud.com/post/80771409167/using-docker-with-github-and-jenkins-for-repeatable