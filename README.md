2️⃣ Initialize Git
cd /root/aks-nginx-sample
git init
git add .
git commit -m "Initial commit"

3️⃣ Create a GitHub Repository

Go to GitHub
 → New repository.

Name: aks-nginx-sample

Leave it empty (no README, no .gitignore)

4️⃣ Add GitHub Remote & Push

Replace <USERNAME> with your GitHub username:

git remote add origin https://github.com/<USERNAME>/aks-nginx-sample.git
git branch -M main
git push -u origin main


✅ Now your project is on GitHub.

=============================================================================================
5️⃣ Import GitHub Repo into Azure DevOps

Go to Azure DevOps
 → your project → Repos.

Click Import a repository.

Paste the GitHub HTTPS URL:

https://github.com/<USERNAME>/aks-nginx-sample.git


Click Import.

✅ Your GitHub repo is now in Azure DevOps.

6️⃣ Set up Pipeline in Azure DevOps

Go to Pipelines → Create Pipeline → GitHub (authorize if needed).

Select your repo aks-nginx-sample.

Azure DevOps will detect azure-pipelines.yml automatically.

Run the pipeline.
=============================================================================================
# AKS Nginx Sample

This project demonstrates deploying an Nginx application on **Azure Kubernetes Service (AKS)** using **Azure DevOps Pipelines**.

## Structure
- `manifests/` → Kubernetes Deployment & Service files
- `azure-pipelines.yml` → CI/CD pipeline definition

## Steps
1. Import this repo into Azure DevOps
2. Create Service Connection to AKS
3. Run pipeline
4. Access Nginx via LoadBalancer external IP
