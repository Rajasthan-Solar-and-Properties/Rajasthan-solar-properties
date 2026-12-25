# Rajasthan Solar and Properties

## Before going live (edit index.html)
1. WhatsApp number is set in PHONE (918949610894).
2. Replace the sample listings in the P list with real ones (photo files go beside index.html).
3. Add your RERA registration number to the footer.

## Push to GitHub
Create an empty public repository on github.com, then in this folder:

    git init
    git add .
    git commit -m "First version"
    git branch -M main
    git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git
    git push -u origin main

## Host (GitHub Pages)
Repository Settings > Pages > Deploy from a branch > main, / (root).

## Domain
1. Buy the domain (for example at Namecheap).
2. In Settings > Pages > Custom domain, enter it and save.
3. At the domain's DNS, add:
   - A records for @: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME for www: YOUR-USERNAME.github.io
4. After DNS updates, tick Enforce HTTPS.
