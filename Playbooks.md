This is for my personal use. Just a collection of responses for common server issues

## NGINX can't restart

`ERROR: for app_nginx_1  Cannot restart container`

```bash
docker ps -a
# get the id for nginx
docker rm $id
docker up -d
```