cd ~/FinOOps-Website
wget "https://i.postimg.cc/SQ898YWR/Neeraj-Singh-photo-Copy.jpg" -O profile.jpg
cat > Dockerfile << 'DOCKER_EOF'
FROM nginx:latest
COPY index.html /usr/share/nginx/html/index.html
COPY profile.jpg /usr/share/nginx/html/profile.jpg
EXPOSE 80
DOCKER_EOF
cat > README.md << 'README_EOF'
<div align="center">

# Neeraj Singh
### FinOps | DevOps | Cloud | Finance Consultant

**Finance + Cloud + Security = Smart Business**

[Live](https://img.shields.io/badge/Live-Demo-6366F1?style=for-the-badge)
[Docker](https://img.shields.io/badge/Docker-Ready-2496ED?style=for-the-badge&logo=docker)
[Nginx](https://img.shields.io/badge/Nginx-Server-009639?style=for-the-badge&logo=nginx)

[🌐 View Live Website](https://neerajsingh-devops.github.io/finops-website/)

</div>

---

## Project Overview - Deep Detail Me

Ye project sirf ek website nahi hai, ye meri poori professional journey hai - ek hi link me. Maine apne 7+ saal ke experience ko is website me dala hai: 5 Saal Finance - US GAAP, FP&A, R2R, O2C, P2P - US / UK clients ke liye kaam kiya. 2 Saal Cloud & DevOps - Genpact me 【entity-Azure¦canonical_name=Azure】, Terraform, Docker, Kubernetes par kaam kiya.

**Problem:** Client ko samjhana mushkil tha ki main Finance bhi janta hu aur Cloud bhi.
**Solution:** Ek aisi website jisme client khud dekh sake - Main kya karta hu, Kitna paisa bacha sakta hu, Meri pricing kya hai, Mujhse WhatsApp par turant baat kaise kare.

> **Goal:** Ek link = Poora Introduction + Poora Business Proposal

---

## How It Works - DevOps First
