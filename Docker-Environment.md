# Docker Environment

This guide walks you through setting up a Docker-based environment to run SpliceREAD without dependency issues or local configuration problems.

---

## 1. Why Docker?

Docker ensures a consistent, isolated environment with all necessary dependencies, regardless of the underlying system. This avoids compatibility issues and simplifies deployment.

---

## 2. Prerequisites

* Install [[Docker Engine](https://docs.docker.com/engine/install/)](https://docs.docker.com/engine/install/) on your machine.
* Verify installation with:

```bash
docker --version
```

---

## 3. Build the Docker Image

Navigate to the root of the cloned `SpliceRead` repository and run:

```bash
docker build -t aspect-gpu .
```

This uses the provided `Dockerfile` to install Python, TensorFlow, and other dependencies such as:

* `numpy`
* `pandas`
* `scikit-learn`
* `matplotlib`


---