1. Environment 
2. Add docker standalone 
3. API 
4. Name and IP address of host with port 2378

yum install docker

vi /lib/systemd/system/docker.service

updated this file to enable portainer to control Decagon's Docker instance

![image (4).png](.attachments.2773/image%20%284%29.png)

systemctl daemon-reload

systemctl restart docker

docker ps -a

updated this file to enable portainer to control Decagon's Docker instance

![](https://www.evernote.com/shard/s521/res/c76f7ba7-5147-6ce8-e6fb-7f4b3c3118a0)

need to copy this file off because it'll get erased and rewritten on the next software update

cp /lib/systemd/system/docker.service /lib/systemd/system/docker.service.bak

Restart Services:

systemctl enable --now jackett or portainer or nextcloud

have to create the service and path files that will replace the docker service when an update occurs

\[Unit\]

Description=Restore Docker UDP settings for Portainer

After=network.target

\[Service\]

Type=simple

ExecStart=/bin/sh /root/dockerreload.sh

User=root

Group=root

\[Install\]

WantedBy=[multi-user.target](http://multi-user.target)

**to create the script that the service runs and the path file yet**

vi /usr/lib/systemd/system/docker-portainer.path

Path\]

PathModified=/usr/lib/systemd/system/docker.service

\[Install\]

WantedBy=multi-user.target