# Docker WordPress Deployment

A containerized WordPress site running on MySQL, orchestrated with Docker Compose. Built to practice container networking, service dependencies, and multi-container application deployment.

## What it does
- Spins up a WordPress container and a MySQL container as linked services
- Uses Docker Compose to manage networking, volumes, and environment configuration between the two

## How to run it
1. Clone this repo
2. Run `docker-compose up -d`
3. Visit `localhost:8080` (or whichever port you configured)

## Built with
Docker • Docker Compose • WordPress • MySQL
