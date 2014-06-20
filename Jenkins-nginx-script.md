	upstream app_server {
		server 127.0.0.1:8080 fail_timeout=0;
	}

	server {
		listen 80;
		listen [::]:80 default ipv6only=on;
		server_name ec2-54-213-219-69.us-west-2.compute.amazonaws.com;
		root /www;

		location / {
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			proxy_set_header Host $http_host;
			proxy_redirect off;

			if (!-f $request_filename) {
			    proxy_pass http://app_server;
			    break;
			}
		}

		location /downloads/ {
			autoindex on;
		}
	}