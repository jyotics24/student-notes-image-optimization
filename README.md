Run:

cat > README.md <<'EOF'
# 📚 Student Notes App — Docker Image Optimization


A Flask-based Student Notes application used to demonstrate **Docker image size optimization**.


This project compares different Docker image configurations and shows how changing the base image and using a `.dockerignore` file can reduce Docker image size.


---


## 🎯 Project Objective


The goal of this project is to optimize the Docker image while keeping the application functional.


The optimization process compares:


1. Python 3.11 Slim image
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

The original Dockerfile used:

FROM python:3.11-slim

The image was built using:

docker build --no-cache -t student-notes-app:original .

The resulting image size was approximately:

73.8 MB
2. Using .dockerignore

A .dockerignore file was added to prevent unnecessary files from being sent to the Docker build context.

.dockerignore
.git
.gitignore
README.md
__pycache__
*.pyc
.env

The image was then rebuilt:

docker build --no-cache -t student-notes-app:dockerignore .

The resulting image size was approximately:

73.8 MB
Result

In this small project, .dockerignore produced only a very small reduction because the application itself has very few files.

However, .dockerignore is important for larger projects because it prevents unnecessary files such as:

Git history
Python cache files
Environment files
Documentation
Build artifacts

from being included in the Docker build context.

🚀 3. Switching to Alpine

The Docker base image was changed from:

FROM python:3.11-slim

to:

FROM python:3.11-alpine

The optimized image was built using:

docker build --no-cache -t student-notes-app:alpine .

The resulting image size was:

27.1 MB
📊 Image Size Comparison

The following measurements were obtained using Docker image inspection:

docker image inspect student-notes-app:original --format='{{.Size}}'


docker image inspect student-notes-app:dockerignore --format='{{.Size}}'


docker image inspect student-notes-app:alpine --format='{{.Size}}'
Results
Version	Image Size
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

The biggest improvement came from switching from the Slim base image to the Alpine base image.

🏗️ Final Dockerfile

The optimized Dockerfile is:

# Use the lightweight Python Alpine image
FROM python:3.11-alpine


# Set the working directory
WORKDIR /app


# Copy dependency file
COPY requirements.txt .


# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt


# Copy application files
COPY . .


# Application port
EXPOSE 5000


# Start the Flask application
CMD ["python", "app.py"]
🗄️ MySQL Container

The application uses a separate MySQL container.

Create the Docker network:

docker network create student-notes-network

Run MySQL:

docker run -d \
  --name student-notes-mysql \
  --network student-notes-network \
  -e MYSQL_ROOT_PASSWORD=root \
  -e MYSQL_DATABASE=student_notes \
  mysql:latest
📝 Create the Notes Table

Create the database table:

docker exec -it student-notes-mysql \
mysql -uroot -proot student_notes \
-e "CREATE TABLE notes (
id INT AUTO_INCREMENT PRIMARY KEY,
title VARCHAR(255) NOT NULL,
content TEXT NOT NULL
);"
🚀 Run the Optimized Application

Run the optimized Alpine image:

docker run -d \
  --name student-notes-optimized \
  --network student-notes-network \
  -p 5002:5000 \
  student-notes-app:alpine

Check the running containers:

docker ps

The application should show:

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

Both the Flask application and MySQL container are connected to:

student-notes-network

The Flask application connects to MySQL using the Docker container hostname:

student-notes-mysql

MySQL connection details:

Host:     student-notes-mysql
Port:     3306
User:     root
Password: root
Database: student_notes

Because both containers are on the same Docker network, Docker's internal DNS allows the Flask application to resolve:

student-notes-mysql

to the MySQL container.

🔍 Useful Docker Commands
List images
docker image ls student-notes-app
Inspect image size
docker image inspect student-notes-app:alpine --format='{{.Size}}'
List containers
docker ps -a
View application logs
docker logs student-notes-optimized
View MySQL logs
docker logs student-notes-mysql
Inspect the Docker network
docker network inspect student-notes-network
🛑 Stop Containers
docker stop student-notes-optimized
docker stop student-notes-mysql
🗑️ Remove Containers
docker rm student-notes-optimized
docker rm student-notes-mysql
⚠️ Development Note

This project is intended for learning and demonstration purposes.

The MySQL credentials used in this project are simple development credentials:

MYSQL_ROOT_PASSWORD=root

For production applications, credentials should be stored using environment variables, Docker secrets, or another secure secrets-management solution.

📈 Key Learning

This project demonstrates that Docker image size can be reduced by:

1. Choosing a lightweight base image

Using:

FROM python:3.11-alpine

instead of:

FROM python:3.11-slim

significantly reduced the image size.

2. Using .dockerignore

Unnecessary files can be excluded from the Docker build context.

3. Measuring the results

Docker image sizes can be compared using:

docker image ls

and:

docker image inspect IMAGE_NAME --format='{{.Size}}'
👨‍💻 Author

Jyotiprakash Khuntia

GitHub: @jyotics24

⭐ If you found this project useful, feel free to star the repository!
EOF