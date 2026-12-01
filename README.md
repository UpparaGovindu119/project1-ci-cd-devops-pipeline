# CI/CD Pipeline for Java Spring Boot App

I made this project to automate deployment for a Java Spring Boot app. From code push to live on 【entity-AWS¦canonical_name=AWS】 - everything happens on its own.

Earlier I used to do everything manually. So I wanted to see how real teams do it.

---

## What I used

Java, Spring Boot, Maven
Git, GitHub
GitHub Actions, Jenkins
SonarQube, Trivy
Docker, Docker Hub
Ansible
【entity-AWS¦canonical_name=AWS】 EC2

---

## What happens in this pipeline

1. First, code comes from GitHub
2. Then Maven builds the app and runs tests
3. Then SonarQube checks if there is any bad code or bugs
4. Then Trivy checks for security problems
5. Then Docker image is made and pushed to Docker Hub
6. At last, it goes to 【entity-AWS¦canonical_name=AWS】 EC2 automatically
   - One way is with GitHub Actions
   - Another way is with Jenkins + Ansible

---

## Before and after - Time and Cost

Before, I used to deploy manually. It took 45 minutes to 1 hour for one deployment. If I did one small mistake, I had to do it again from start.

After this pipeline, deployment takes around 10 minutes. Everything happens in one go. And if something breaks, I can bring back the old image in 2 to 3 minutes.

Time saved: 45 minutes to 10 minutes for every deployment.
Cost saved: This is a small project, so I can't say an exact cost number. But my time got saved, mistakes reduced, and I didn't have to do the same work again and again. So overall effort and cost became less than manual work.

---

## What I learnt

- How CI/CD actually works in real life
- How to use Jenkins and GitHub Actions
- How to add SonarQube and Trivy in a pipeline
- How to Dockerize a Java app
- How to deploy to EC2 with Ansible
- How to rollback when something fails

---

## About me

I am Govindu Uppara from Hyderabad.
I am looking for a DevOps Intern / Junior DevOps role.
I can join immediately.

LinkedIn: linkedin.com/in/govindu-uppara-771a5822a
GitHub: github.com/UpparaGovindu119
