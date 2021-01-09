``` nginx
server {
    listen 443 ssl http2;
    listen [::]:443 ssl http2;
    server_name  example.com;
    location / {
        proxy_pass http://127.0.0.1:16745;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
    location /ws/ {
        proxy_pass http://127.0.0.1:16745;
        proxy_set_header Host $host;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
    }
    
    location /sync/ {
        proxy_pass http://127.0.0.1:16745;
        proxy_set_header Host $host;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "Upgrade";
    }
}
```