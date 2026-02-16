# 🚀 Production-Grade SonarQube Setup with Azure DevOps (Self-Hosted)

## 📌 Overview

Complete end-to-end setup of SonarQube integrated with Azure DevOps
using a self-hosted agent, secured with HTTPS using Let's Encrypt SSL.

Architecture:

Developer → Azure Repos → Azure Pipeline → Maven Build → SonarQube →
PostgreSQL → Quality Gate → Build Status

------------------------------------------------------------------------

# 1️⃣ Infrastructure Setup (Azure VM)

## VM Details

-   OS: Ubuntu 24.04 LTS
-   Memory: Minimum 4GB recommended
-   Public Domain: sonar.digwi.online
-   Reverse Proxy: Nginx
-   SSL: Let's Encrypt (Certbot)
-   Database: PostgreSQL

Why VM? - Production-grade control - Persistent storage - Required
memory for Elasticsearch - SSL and domain-based secure access

------------------------------------------------------------------------

# 2️⃣ Install Java 17

``` bash
sudo apt update
sudo apt install openjdk-17-jdk -y
java -version
```

SonarQube 9.9 LTS requires Java 17.

------------------------------------------------------------------------

# 3️⃣ Install PostgreSQL

``` bash
sudo apt install postgresql postgresql-contrib -y
```

Production SonarQube does NOT support embedded DB.

------------------------------------------------------------------------

# 4️⃣ Configure Database

``` bash
sudo -i -u postgres
psql
```

``` sql
CREATE DATABASE sonarqube;
CREATE USER sonar WITH ENCRYPTED PASSWORD 'StrongPassword';
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonar;
ALTER DATABASE sonarqube OWNER TO sonar;
\c sonarqube
ALTER SCHEMA public OWNER TO sonar;
GRANT ALL ON SCHEMA public TO sonar;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public TO sonar;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public TO sonar;
\q
```

------------------------------------------------------------------------

# 5️⃣ Install SonarQube

``` bash
cd /opt
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-9.9.3.79811.zip
sudo unzip sonarqube-9.9.3.79811.zip
sudo mv sonarqube-9.9.3.79811 sonarqube
```

------------------------------------------------------------------------

# 6️⃣ Configure sonar.properties

File: `/opt/sonarqube/conf/sonar.properties`

    sonar.jdbc.username=sonar
    sonar.jdbc.password=StrongPassword
    sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube

------------------------------------------------------------------------

# 7️⃣ Create Sonar User

``` bash
sudo useradd sonar
sudo chown -R sonar:sonar /opt/sonarqube
```

------------------------------------------------------------------------

# 8️⃣ Create Systemd Service

File: `/etc/systemd/system/sonarqube.service`

    [Unit]
    Description=SonarQube service
    After=syslog.target network.target

    [Service]
    Type=forking
    User=sonar
    Group=sonar
    ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
    ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop
    Restart=always

    [Install]
    WantedBy=multi-user.target

``` bash
sudo systemctl daemon-reload
sudo systemctl enable sonarqube
sudo systemctl start sonarqube
```

------------------------------------------------------------------------

# 9️⃣ Configure Nginx Reverse Proxy

``` bash
sudo apt install nginx -y
```

Create config:

`/etc/nginx/sites-available/sonarqube`

    server {
        listen 80;
        server_name sonar.digwi.online;

        location / {
            proxy_pass http://localhost:9000;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }

Enable site:

``` bash
sudo ln -s /etc/nginx/sites-available/sonarqube /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```

------------------------------------------------------------------------

# 🔐 1️⃣0️⃣ Configure SSL using Let's Encrypt (Certbot)

## Step 1 --- Install Certbot

``` bash
sudo apt install certbot python3-certbot-nginx -y
```

## Step 2 --- Generate SSL Certificate

``` bash
sudo certbot --nginx -d sonar.digwi.online
```

Certbot will:

-   Validate domain ownership
-   Generate certificate
-   Automatically update Nginx config
-   Enable HTTPS redirect

## Step 3 --- Verify Auto-Renewal

``` bash
sudo certbot renew --dry-run
```

Certificates are stored in:

    /etc/letsencrypt/live/sonar.digwi.online/

This ensures secure HTTPS communication.

------------------------------------------------------------------------

# 🔟 Azure DevOps Integration

## Install Extension

Install "SonarQube" extension from Azure DevOps Marketplace.

## Create Service Connection

-   Server URL: https://sonar.digwi.online
-   Token: Generated from SonarQube → My Account → Security

------------------------------------------------------------------------

# 1️⃣1️⃣ Self-Hosted Agent Setup (Windows)

Installed: - Java 17 - Maven 3.9.x

Set: - JAVA_HOME - Update PATH

Important: Restart Azure Pipelines Agent service after updating
environment variables.

------------------------------------------------------------------------

# 1️⃣2️⃣ Azure Pipeline YAML

``` yaml
trigger:
  - main

pool:
  name: Self-hosted-pool

steps:
  - task: SonarQubePrepare@8
    inputs:
      SonarQube: 'sonarqube-sp'
      scannerMode: 'other'
      extraProperties: |
        sonar.projectKey=demo-java-app
        sonar.projectName=demo-java-app
        sonar.java.binaries=target/classes

  - task: Maven@3
    inputs:
      mavenPomFile: 'pom.xml'
      goals: 'clean verify sonar:sonar'
      publishJUnitResults: true
      testResultsFiles: '**/surefire-reports/TEST-*.xml'

  - task: SonarQubePublish@8
    inputs:
      pollingTimeoutSec: '300'
```

------------------------------------------------------------------------

# 🎯 Quality Gate Enforcement

-   Ensures no new bugs
-   Enforces coverage rules
-   Fails pipeline if conditions not met
-   Enables DevSecOps shift-left strategy

------------------------------------------------------------------------

# ✅ Final Outcome

✔ SonarQube deployed on Azure VM\
✔ PostgreSQL configured\
✔ HTTPS secured via Let's Encrypt\
✔ Azure DevOps integrated\
✔ CI pipeline with Quality Gate enforcement

------------------------------------------------------------------------

# 🚀 Future Enhancements

-   Integrate Azure Key Vault
-   Enable PR decoration
-   Add branch policies
-   Backup PostgreSQL
-   Containerize SonarQube
-   Monitoring integration

------------------------------------------------------------------------

**Author: Digwijay Patil** DevOps \| Azure \| CI/CD \| Automation
