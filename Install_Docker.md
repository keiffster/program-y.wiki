# Installing Program-y Using Docker

I've had a number of requests to be able to install Program-y using Docker, as a precursor I have just published an live version of Program-Y to AWS Lightsail instance, this required configuration an Ubuntu 16.04 LTS instance and using Systemd as the service management tool. For my own piece of mind and ensuring I didn't have to buy a new Linux machine, I used Docker myself.

In parallel, another user has created a Docker file for using Centos.

These are located in the top level /Docker folder.

I'll add more dockerfiles as I add more configurations, specifically how to run a multi client bot using a single bot grammar and individual lightweight bots exposing different client interfaces
