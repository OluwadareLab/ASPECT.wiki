# Setup Guide

This guide will walk you through setting up the SpliceRead environment, downloading the required files, and getting started with Docker.

---

## 1. Clone the Repository

```bash
git clone https://github.com/OluwadareLab/ASPECT.git
cd ASPECT
```

---

## 2. Download Data and Models

Download the Zenodo archive `ASPECT_Files.zip`:

📦 **DOI**: [https://doi.org/10.5281/zenodo.15538290](https://doi.org/10.5281/zenodo.1553829xtr0)

Then extract it and **replace** the following folders in the repo:

* Replace the placeholder `data/` folder with the one from the archive.
* Replace the placeholder `models/` folder with the extracted model folder.

## 3. Build the Docker Image

Ensure Docker is installed on your system.

Then build the image:

```bash
docker build -t aspect-gpu .
```

---
You're now ready to run scripts from outside the container.


