# Diet Analytics Cloud

Nutrition analytics for a recipe dataset (`All_Diets.csv`: diet type, cuisine, protein, carbs, fat), built in stages from a Dockerized analysis script to a serverless Azure backend with a Flask dashboard.

SAIT Software Development team project, Oct to Dec 2025.

> 한국어 요약: 레시피 영양 데이터(식단 종류별 단백질·탄수화물·지방)를 분석하는 프로젝트예요. 1단계는 분석 스크립트를 Docker 이미지로 만들고 GitHub Actions로 빌드·실행했고, 2단계는 Azure Functions 백엔드와 Flask 대시보드로 옮겼어요. SAIT 팀 프로젝트입니다.

## What it does

- Cleans the dataset and computes average macros per diet type, top protein recipes per diet, and the most common cuisine per diet.
- Saves the results as CSV files and charts.
- Phase 2 serves the results from an Azure Function (HTTP API) and shows them in a Flask dashboard with login.

## Project layout

```text
phase1-docker/   Analysis script, Docker image, docker-compose, Azurite blob simulation
phase2-azure/    Flask dashboard + Azure Functions backend (blob trigger + HTTP API)
.github/workflows/
  ci.yml                     Runs the analysis, builds the image, checks Python syntax
  phase1-dockerhub.yml       Manual: build, push to Docker Hub, run the container
  phase2-azure-function.yml  Manual: deploy the Azure Functions backend
```

## Phase 1: Docker + CI/CD

- `data_analysis.py` (pandas, matplotlib) produces summary CSVs and charts.
- The Dockerfile packages it; `docker-compose.yml` runs it with `data/` and `outputs/` mounted.
- `lambda_function.py` simulates the cloud step locally: it reads the CSV from Azurite (the Azure Blob Storage emulator), computes averages and writes JSON as a stand-in for a NoSQL store.

```bash
cd phase1-docker
pip install -r requirements.txt
python data_analysis.py --csv data/All_Diets.csv --out outputs --topn 5

# or with Docker
docker build -t diet-analysis .
docker run --rm -v "$PWD/data:/app/data" -v "$PWD/outputs:/app/outputs" diet-analysis

# Azurite simulation (needs Azurite running and: pip install azure-storage-blob)
python lambda_function.py
```

## Phase 2: Azure Functions + Flask dashboard

- `functions_nutrition/DietAnalysisFunction`: blob trigger. When `All_Diets.csv` changes in Blob Storage, it cleans the data and writes `Cleaned_All_Diets.csv` and `summaries.json`.
- `functions_nutrition/GetDietResults`: HTTP API (`GET /api/diet-results`) that returns the precomputed results.
- `app.py`: Flask dashboard with charts, filters by diet type, email/password sign-up and login, and optional Sign in with GitHub (OAuth).

```bash
cd phase2-azure
pip install -r requirements.txt
cp .env.example .env   # set SECRET_KEY; GitHub OAuth values are optional
python app.py          # http://127.0.0.1:5000
```

The local user database is created at `instance/users.db` on first run. It is git-ignored and must never be committed.

## Tech

Python, pandas, matplotlib, seaborn, Docker, docker-compose, GitHub Actions, Azure Functions, Azure Blob Storage (Azurite locally), Flask, Flask-SQLAlchemy, Authlib (GitHub OAuth).

## Team and my part

Team project with Gurman Harika and Parminder (names as in the original commit history).

My part (Dongjeen Han):
- Phase 1: set up the analysis script, Dockerfile, docker-compose and the GitHub Actions pipeline that builds, pushes and runs the image.
- Phase 2: started the Azure Functions backend (blob trigger), added the HTTP results endpoint and the first Flask dashboard, and set up CI.

Teammates added the Azurite simulation script, the login and GitHub OAuth pages, and later chart and styling updates.

## Notes

- This repository combines two earlier class repositories with a fresh history. A local database file that held test accounts was left out on purpose.
- Deployment workflows run only when started by hand, and need their secrets set in the repository settings first.
