# CodeAlpha Docker Web Server — Task 4

## Milestone 1
- Installed Docker on Ubuntu 22.04.5 LTS.
- Started the `my-webserver` Nginx container on port 8080.
- Verified it with `curl http://localhost:8080` and saw the Nginx welcome page.

## Milestone 2
- Created a custom `index.html` page.
- Created a `Dockerfile` using `nginx:alpine`.
- Built the image as `codealpha-webserver`.
- Started `codealpha-webserver-container` on port 8081.
- Verified the custom page with `curl http://localhost:8081`.
- Confirmed both containers were running with `sudo docker ps`.

## Run the custom web server

```bash
sudo docker build -t codealpha-webserver .
sudo docker run -d --name codealpha-webserver-container -p 8081:80 codealpha-webserver
