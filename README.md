# Welcome to Docker
**Languages:** [![JavaScript 76.8%](https://img.shields.io/badge/JavaScript-76.8%25-F7DF1E?style=flat-square)](https://github.com/karitselmuthu/welcome-to-docker/languages) [![CSS 10.8%](https://img.shields.io/badge/CSS-10.8%25-663399?style=flat-square)](https://github.com/karitselmuthu/welcome-to-docker/languages) [![HTML 6.2%](https://img.shields.io/badge/HTML-6.2%25-E34F26?style=flat-square)](https://github.com/karitselmuthu/welcome-to-docker/languages) [![Dockerfile 6.2%](https://img.shields.io/badge/Dockerfile-6.2%25-2496ED?style=flat-square)](https://github.com/karitselmuthu/welcome-to-docker/languages)

[![merge-main-into-small-image.yml](https://github.com/karitselmuthu/welcome-to-docker/actions/workflows/merge-main-into-small-image.yml/badge.svg)](https://github.com/karitselmuthu/welcome-to-docker/actions/workflows/merge-main-into-small-image.yml)



This is a repo for new users getting started with Docker.

You can try it out using the following command.
```
docker run -d -p 8088:80 --name welcome-to-docker docker/welcome-to-docker
```
And open `http://localhost:8088` in your browser.

# Building

Maintainers should see [MAINTAINERS.md](MAINTAINERS.md).

Build and run:
```
docker build -t welcome-to-docker . 
docker run -d -p 8088:3000 --name welcome-to-docker welcome-to-docker
```
Open `http://localhost:8088` in your browser.
