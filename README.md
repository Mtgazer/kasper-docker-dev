# Kasper - HTML & CSS Website

A responsive website built using HTML and CSS, containerized with Docker and served using Nginx.

## Technologies Used

- HTML5
- CSS3
- Docker
- Nginx

## Project Structure

```text
kasper/
├── css/
│   └── kasper.css
├── index.html
├── Dockerfile
├── README.md
└── .gitignore
```

## Run with Docker

### 1. Build the Docker Image

```bash
docker build -t kasper .
```

### 2. Run the Container

```bash
docker run -d -p 8080:80 --name kasper-site kasper
```

### 3. Open the Website

Visit:

http://localhost:8080

### Stop the Container

```bash
docker stop kasper-site
```

### Remove the Container

```bash
docker rm kasper-site
```

## Development

To enable live updates while developing:

```bash
docker run -d \
  --name kasper-dev \
  -p 8080:80 \
  -v "$PWD:/usr/share/nginx/html:ro" \
  nginx:alpine
```

Changes saved to the project files will be reflected after refreshing the browser.

## Author

Created as a learning project for HTML, CSS, and Docker.