did.

# 📚 Student Notes App — Docker Image Optimization


A Flask-based Student Notes application used to demonstrate **Docker image size optimization**.


This project compares different Docker image configurations and demonstrates how choosing a lightweight base image and using a `.dockerignore` file can reduce Docker image size while keeping the application functional.


---


## 🎯 Project Objective


The goal of this project is to optimize a Docker image and measure the impact of different optimization techniques.


The optimization process compares:


1. Python 3.11 Slim
2. Python 3.11 Slim + `.dockerignore`
3. Python 3.11 Alpine + `.dockerignore`


The final optimized image is approximately **63% smaller** than the original image.


---


## 🛠️ Tech Stack


| Technology | Purpose |
|---|---|
| Python 3.11 | Application language |
| Flask | Web framework |
| MySQL | Database |
| Docker | Containerization |
| Alpine Linux | Lightweight base image |
| HTML/CSS | Frontend |


---


## 📁 Project Structure


```text
student-notes-image-optimization/
│
├── app.py
├── Dockerfile
├── requirements.txt
├── README.md
├── .dockerignore
├── .gitignore
│
└── templates/
    └── index.html
🐳 Docker Image Optimization
1. Original Docker Image

The original Dockerfile used the Python Slim image:

FROM python:3.11-slim

The image was built using:

docker build --no-cache -t student-notes-app:original .

The image size was measured using:

docker image inspect student-notes-app:original --format='{{.Size}}'

Result:

73.8 MB
2. Using .dockerignore

A .dockerignore file was added to prevent unnecessary files from being included in the Docker build context.

.dockerignore
.git
.gitignore
README.md
__pycache__
*.pyc
.env

The image was rebuilt using:

docker build --no-cache -t student-notes-app:dockerignore .

The resulting image size was approximately:

73.8 MB
Result

For this small project, .dockerignore produced only a very small reduction in the actual image size.

This is expected because the application contains very few files.

However, .dockerignore is an important Docker optimization technique because it prevents unnecessary files from being sent to the Docker build context.

Examples include:

Git history
Python cache files
Environment files
Documentation
Build artifacts
Local development files

For larger projects, this can significantly reduce the build context size and improve build performance.

🚀 3. Switching to Alpine

The Docker base image was changed from:

FROM python:3.11-slim

to:

FROM python:3.11-alpine

The optimized image was built using:

docker build --no-cache -t student-notes-app:alpine .

The image size was measured using:

docker image inspect student-notes-app:alpine --format='{{.Size}}'

Result:

27.1 MB
📊 Image Size Comparison

The following measurements were obtained using Docker image inspection.

Image Version	Image Size
Python 3.11 Slim	73.8 MB
Slim + .dockerignore	73.8 MB
Alpine + .dockerignore	27.1 MB
Final Reduction
73.8 MB → 27.1 MB

Approximate reduction:

63.3%

The Alpine-based image is therefore significantly smaller than the original Slim-based image.

🔬 Optimization Summary
                 Docker Image Optimization


                    Python 3.11 Slim
                           │
                           ▼
                       73.8 MB
                           │
                           │ Add .dockerignore
                           ▼
                       73.8 MB
                           │
                           │ Change base image
                           ▼
                  Python 3.11 Alpine
                           │
                           ▼
                       27.1 MB

The biggest improvement came from changing the base image from:

python:3.11-slim

to:

python:3.11-alpine
🏗️ Final Dockerfile

The optimized Dockerfile is:

# Use the lightweight Python Alpine image
FROM python:3.11-alpine


# Set the working directory
WORKDIR /app


# Copy dependency file
COPY requirements.txt .


# Install Python dependencies without storing pip cache
RUN pip install --no-cache-dir -r requirements.txt


# Copy application files
COPY . .


# Application port
EXPOSE 5000


# Start the Flask application
CMD ["python", "app.py"]
🗄️ MySQL Container

The Flask application uses a separate MySQL container.

Both containers communicate through a Docker bridge network.

Create the Docker Network
docker network create student-notes-network

If the network already exists, Docker will report that it already exists. In that case, you can continue using it.

Check existing networks with:

docker network ls
Run MySQL
docker run -d \
  --name student-notes-mysql \
  --network student-notes-network \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=student_notes \
  mysql:latest

Check the MySQL container:

docker ps
📝 Create the Notes Table

Create the notes table inside the student_notes database:

docker exec -it student-notes-mysql \
mysql -uroot -proot student_notes \
-e "CREATE TABLE notes (
id INT AUTO_INCREMENT PRIMARY KEY,
title VARCHAR(255) NOT NULL,
content TEXT NOT NULL
);"
🚀 Run the Optimized Application

Run the Alpine-based application:

docker run -d \
  --name student-notes-optimized \
  --network student-notes-network \
  -p 5002:5000 \
  student-notes-app:alpine

Check the running containers:

docker ps

The application container should show:

0.0.0.0:5002->5000/tcp
🌐 Access the Application

Open the application in your browser:

http://localhost:5002

The application supports:

➕ Adding notes
📖 Viewing notes
🗑️ Deleting notes
💾 Storing notes in MySQL
🔗 Docker Network

The Flask application and MySQL container are connected to:

student-notes-network

The Flask application connects to MySQL using the Docker container hostname:

student-notes-mysql
MySQL Configuration
Host:     student-notes-mysql
Port:     3306
User:     root
Password: root
Database: student_notes

Because both containers are connected to the same Docker network, Docker's internal DNS allows the Flask container to resolve:

student-notes-mysql

to the MySQL container.

🔍 Useful Docker Commands
List Docker Images
docker image ls

List only the Student Notes images:

docker image ls student-notes-app
Inspect Image Size
docker image inspect student-notes-app:original --format='{{.Size}}'
docker image inspect student-notes-app:dockerignore --format='{{.Size}}'
docker image inspect student-notes-app:alpine --format='{{.Size}}'
List Containers

Running containers:

docker ps

All containers:

docker ps -a
View Application Logs
docker logs student-notes-optimized
View MySQL Logs
docker logs student-notes-mysql
Inspect Docker Network
docker network inspect student-notes-network
🛑 Stop Containers

Stop the Flask application:

docker stop student-notes-optimized

Stop MySQL:

docker stop student-notes-mysql
🗑️ Remove Containers

Remove the Flask container:

docker rm student-notes-optimized

Remove the MySQL container:

docker rm student-notes-mysql
⚠️ Development Note

This project is intended for learning and demonstration purposes.

The MySQL credentials used in this project are simple development credentials:

MYSQL_ROOT_PASSWORD=root

For production applications, credentials should not be hard-coded.

Instead, use:

Environment variables
Docker secrets
Secret-management systems
Secure configuration services
📈 Key Learnings

This project demonstrates several Docker image optimization techniques.

1. Choose a Lightweight Base Image

Changing:

FROM python:3.11-slim

to:

FROM python:3.11-alpine

reduced the image size from approximately:

73.8 MB

to:

27.1 MB
2. Use .dockerignore

A .dockerignore file prevents unnecessary files from being sent to the Docker build context.

This is especially useful for larger applications and helps keep Docker builds cleaner and more efficient.

3. Measure Image Size

Docker provides commands for measuring image size:

docker image ls

and:

docker image inspect IMAGE_NAME --format='{{.Size}}'

Measuring the image before and after optimization makes it possible to demonstrate the actual impact of the changes.

📌 Final Result

The optimization process produced the following result:

Original:


Python 3.11 Slim
       ↓
    73.8 MB




Optimized:


Python 3.11 Alpine
       ↓
    27.1 MB
📉 Image Size Reduction

Approximately 63.3% smaller

73.8 MB → 27.1 MB

The application continued to run successfully after switching to the Alpine-based image.

👨‍💻 Author

Jyotiprakash Khuntia

GitHub: @jyotics24