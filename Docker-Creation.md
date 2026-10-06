# Docker Creation

Documenting the Docker image creation and deployment, with screenshots from the deployment video.

## 1. The Dockerfile

`CS651_Part1_Launchpad/DockerContainer/Dockerfile` — Apache (`httpd:2.4`) serving the compiled `dist/` site:

```dockerfile
FROM httpd:2.4
COPY ./dist/ /usr/local/apache2/htdocs/
EXPOSE 80
```

## 2. Install Docker on EC2

```bash
sudo apt install docker.io -y
docker --version
sudo systemctl status docker
```

## 3. Build the image

On the instance, from `~/CS651_Part1_Launchpad/`:

```bash
sudo docker build -f DockerContainer/Dockerfile -t roomwise .
```

![EC2 launch](https://github.com/LinnKhantCho2002/CS651-Project1-Part2/raw/main/screenshots/01-ec2-launch.jpg)

## 4. Open port 3001

EC2 port 80 was already occupied by a host Apache, so the container publishes on port 3001. Security group inbound rule: Custom TCP 3001 from `0.0.0.0/0`.

![Security group](https://github.com/LinnKhantCho2002/CS651-Project1-Part2/raw/main/screenshots/02-security-group.jpg)

## 5. Run the container

```bash
sudo docker run -d -p 3001:80 --name roomwise roomwise
```

Port flow: browser → EC2 port 3001 → container port 80 (Apache).

![Instance and terminal](https://github.com/LinnKhantCho2002/CS651-Project1-Part2/raw/main/screenshots/04-instance-terminal.jpg)

## 6. Verify

![Site live](https://github.com/LinnKhantCho2002/CS651-Project1-Part2/raw/main/screenshots/05-site-live.jpg)

No DockerHub/ECR/ECS was used — the image was built directly on the EC2 instance from the `DockerContainer/Dockerfile` in this repo.
