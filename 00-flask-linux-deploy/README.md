# Project 0: Manual Flask Deployment on Linux

## Goal
Deploy a Flask app with a PostgreSQL database on an Ubuntu server, by hand,
to understand how a production Linux setup works before automating it.

## Why
Later projects (Docker, CI/CD, Kubernetes) automate what I do manually here.
This project teaches me what those tools replace and how to debug them.

## Stack
- Ubuntu 24.04 LTS (WSL2 on Windows)
- Flask, PostgreSQL
- Gunicorn, systemd, Nginx
- ufw firewall
- Bash, cron

## Planned architecture
Browser -> Nginx (HTTPS) -> Gunicorn -> Flask app -> PostgreSQL

(Diagram to be added in docs/)

## Status
| Day | Task | Done |
|-----|------|------|
| 1 | Repo, Ubuntu 24.04 environment, SSH key, first commit | Yes |
| 2 | Flask and PostgreSQL by hand | Yes |
| 3 | Gunicorn and systemd | No |
| 4 | Nginx and ufw firewall | No |
| 5 | HTTPS (self-signed certificate) | No |
| 6 | Bash setup script and cron backups | No |
| 7 | Break-and-fix drills, troubleshooting log | No |

## What I did so far
- Day1: 
- Set up Ubuntu 24.04 (WSL2), a GitHub SSH key, and the repo.
- Day2 :
- Installed PostgreSQL and created database `flaskdb` and user `flaskuser`.
- Created a Python venv and installed Flask and psycopg2-binary.
- Wrote a simple Flask app that counts page visits in PostgreSQL.
- Kept the database password out of the code, using the `DB_PASSWORD` environment variable.
- Tested it locally with `curl`.


## Notes
- HTTPS uses a self-signed certificate because this runs locally.
- Not deployed on AWS. This is a local Linux project.

## How to run
To be added as the project is built.

## Troubleshooting log
See [docs/troubleshooting-log.md](docs/troubleshooting-log.md)
