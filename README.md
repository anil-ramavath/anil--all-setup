# docker-conatiners
```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

## CI-CD-CM VM

```text
Ci-Cd-CM VM
│
├── Jenkins container
│   └── /opt/jenkins_home
        -v /opt/jenkins_home:/var/jenkins_home \
│
├── SonarQube container
│   ├── /opt/sonarqube/data
│   ├── /opt/sonarqube/logs
│   └── /opt/sonarqube/extensions

        -v /opt/sonarqube/data:/opt/sonarqube/data \
        -v /opt/sonarqube/logs:/opt/sonarqube/logs \
        -v /opt/sonarqube/extensions:/opt/sonarqube/extensions \
│
└── Nexus container
    └── /opt/nexus-data

     -v /opt/nexus-data:/nexus-data \
```
