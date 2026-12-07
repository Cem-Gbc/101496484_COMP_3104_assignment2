# 101496484_COMP_3104_assignment2

COMP3104 DevOps - Assignment 2
Cem Dudu - Student ID 101496484

This repository was created and pushed from VM1 (vm1-jenkins) on Microsoft Azure.

## Virtual machines

| VM | Installed | Public IP | URL |
|----|-----------|-----------|-----|
| vm1-jenkins | Java 21, Jenkins, Docker, Git | 20.80.33.89 | http://20.80.33.89:8080 |
| vm2-sonarqube | Java 21, PostgreSQL 16, SonarQube | 20.102.240.53 | http://20.102.240.53:9000 |

Both VMs run Ubuntu 24.04 LTS in the resource group rg-comp3104-a2 (North Central US).

## Files

- hello.txt - first file, created on VM1
- Jenkinsfile - simple declarative pipeline (checkout, echo, docker --version)
