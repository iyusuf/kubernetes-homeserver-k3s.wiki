# Kubernetes Home Lab

##**Description** 
* Excited to share my latest GitHub repository on Kubernetes using K3s!*



I've been diving deep into Kubernetes, and I wanted to learn it from a software developer’s perspective. I chose K3s for my home lab setup due to its ease of installation and low resource requirements.



In this first iteration, I focused on deploying a simple 3-tier web application on a single-node Kubernetes cluster. Here’s the setup:



- Frontend: A minimal HTML and pure JavaScript web page.

- Backend: A Python FastAPI-based API server.

- Database: PostgreSQL as the RDBMS.



The components are intentionally kept straightforward, allowing me to concentrate on the core challenge: How do these layers communicate within Kubernetes, and how can I expose my frontend to the outside world?



For extra fun, I also implemented a Cloudflare Tunnel to make the web app accessible over the internet. 



The Wiki pages and code base are serving as my personal work journal and notes to remind me of what I’m doing so I can recreate my work in the future. Writing the wikis forces me to think deeply, helping me to learn better through documentation.



This project has been a great learning experience, and I'm documenting everything through Wiki pages in the repository to help others who might want to follow a similar journey.

## Table of Content:
- **[K3S Hello World with 3 Tier Web Application](kubernetes-onprem-k3s-helloworld)**
- **[FastAPI with Kubernetes K3s](fastapi_with_kubernetes)**
- **[Enable SSL/TLS with Let's Encrypt + CloudFlare + K3s](lets_encrypt_with_kubernetes_cloudflare)**
- **[How to use private docker repository from k3s](private_docker_repository_with_k3s)**
- **[Some useful **kubectl** aliases](Kubectl-aliases)**
