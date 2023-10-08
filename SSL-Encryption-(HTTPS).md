To complete the steps outlined on the page there are some prerequisites.

You must have
* A server running a modern Linux distro (the instructions are for Ubuntu 20.04 or newer).
* A domain name with an A record indicating the IP address of your server. Subdomains are fine, and multiple projects should be able to share the same domain name and server, provided that you are configuring your projects to run over different ports.
* A BOFS project running on the same server you are performing this configuration on.

There are two parts to get your BOFS project accessible over HTTPS (at least for these instructions): setting up Nginx as a proxy and acquiring a valid SSL certificate.

Nginx Proxy
-----------

We will use the Nginx web server as a proxy server to redirect traffic from Nginx to a BOFS project that is currently running on your server.

1. Install nginx if it isn't already installed.
`sudo apt install nginx`

2. Remove the default configuration `sudo rm /etc/nginx/sites-enabled/default`. (This is a symbolic link to a file in `sites-available/`, you you aren't losing anything.)

3. Create a new file via nano: `sudo nano /etc/nginx/sites-enabled/bofs`*

4. Inside that file, add the following (and adjust it to fit your use case), then save the file.

```
server {
        listen 80;  # Or whatever else you want. This should be different than the BOFS project's port
	server_name your_domain_name_here;  # Make sure you set this to your own domain name.
        location / {
                resolver 8.8.8.8;
                proxy_pass http://localhost:5001;  # localhost will work here, and the port should be the port you configured in your BOFS project.
                proxy_set_header Host $http_host;
                proxy_set_header X-Real-IP $remote_addr;
        }
}
```

5. Reload Nginx `sudo systemctl reload nginx`

If you were successful, then you should be able to access you project via `http://your_domain_name_here` (if you used port 80; append your port via :port if you specified something other than 80). We do not yet have SSL/HTTPS set up, but we're almost there.


Enabling Encryption
-------------------

1. Install certbot: `snap install --classic certbot`
2. Run certbot and answer the questions it asks: `certbot --nginx`

That should be it! Try accessing your project via `https://your_domain_name_here`.

***

*Note, it's generally a better practice to create a file inside of sites-available and then create a symlink to sites-enabled, but this guide skips those steps for brevity, and because most BOFS projects will only be active temporarily.  
