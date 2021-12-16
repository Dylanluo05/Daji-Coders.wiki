## Deployment Guide
* **AWS (Amazon Web Services) for website hosting**
* **In file `requirements.txt`, write down all the libraries the package uses, as well as the version**
> **Ex**: `import flask # Import the module`
> `flask==version`
* **Java Web Application to input SSH into the server**
* **Free domain name from freenom.com**
* Domain name: dajicoders.cf; **Then connect server to domain**
* **Create service file to run Web Application**
* **Set up NginX for HTTP in Web Applications**

## After Deployment...
> * Pull from GitHub
> * Check for updates / Update any dependencies
> * Restart Service File (NginX)
### To Update... 
> * `cd ~/Daji-Coders`
> * `source homesite/bin/activate`
> * `sudo systemctl restart nginx`
> * `git pull`

## Frequency
> * **Deploy Time:** 10 P.M.
> * **Commits:** All git commits should be updated before deployment.
> * **Website Update:** 2 times a week before review
> * **Back Up:** All other members will take over the role if the Deployment Manager is absent/unavailable.

## Gunicorn Configuration File
`[Unit]`
`Description=Gunicorn instance to serve homesite web project`
`After=network.target`

`[Service]`
`User=pi`
`Group=www-data`
`WorkingDirectory=/home/pi/flask-idea-homesite`
`Environment="PATH=/home/pi/flask-idea-homesite/homesite/bin"`
`ExecStart=/home/pi/flask-idea-homesite/homesite/bin/gunicorn --workers 3 --bind unix:homesite.sock -m 007 main:app`

`[Install]`
`WantedBy=multi-user.target`

## Service Configuration File
> server {
>    listen 80;
>    listen [::]:80;
>    server_name idea.nighthawkcodingsociety.com;
>
>    location / {
>        include proxy_params;
>        proxy_pass http://unix:/home/pi/flask-idea-homesite/homesite.sock;
>    }
>
>}