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

The final Alpine-based image is approximately **63% smaller** than the original Slim-based image.

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python 3.11 | Application language |
| Flask | Web framework |
| MySQL | Database |
| Docker | Containerization |
| Alpine Linux | Lightweight container base image |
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