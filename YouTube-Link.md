# YouTube Link

**Part 2 demo video:** https://www.youtube.com/watch?v=5XGYLz5UdvA

The video documents the full Part 2 deployment and walkthrough (~18 min):

- **Docker creation:** installing Docker on the EC2 Ubuntu instance, building the `roomwise` image from `DockerContainer/Dockerfile` (Apache + compiled `dist/` files).
- **Deployment:** transferring the project via `scp`, opening port 3001 in the security group, running the container (`-p 3001:80`), allocating an Elastic IP.
- **Website running:** all five Roomwise pages on the deployed EC2 site with the URL (`http://100.25.220.164:3001`) clearly shown, plus the CSS styling and JavaScript/Bootstrap interactions.
