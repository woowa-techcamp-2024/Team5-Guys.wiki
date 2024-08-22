- DNS 서브 도메인 추가

![image](https://github.com/user-attachments/assets/22da8fa8-2543-4675-94e3-32b942162821)


- ssl 인증서 추가

```bash
sudo certbot --nginx -d logbat.info -d www.logbat.info -d api.logbat.info -d sdk.logbat.info
```

```bash
cd /etc/nginx/sites-enabled
```

```bash
sudo vi default
```

- nginx 설정 추가

```
server {
    listen 80;
    listen [::]:80;
    server_name sdk.logbat.info;

    return 301 https://$host$request_uri; # HTTP 요청을 HTTPS로 리디렉션
    # managed by Certbot
}
```

```
server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name sdk.logbat.info;

    ssl_certificate /etc/letsencrypt/live/logbat.info/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/logbat.info/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

    root /var/www/sdk;  # 정적 파일이 있는 경로로 설정하세요

    location / {
        try_files $uri $uri/ =404;
    }
}
```

- /var/www/sdk 아래에 정적 파일 추가

- nginx 재시작

```
sudo nginx -t
sudo systemctl restart nginx
```

https://sdk.logbat.info/sdk.js