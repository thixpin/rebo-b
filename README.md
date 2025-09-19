# DevOps Homework - Task D

This document contains my answers for Task D.

---

## How did you test your pipelines?

1. **Local Tests**: Ran `doxygen`, `sed`, `tar`, and `python` on Linux to confirm tools and commands worked.  
2. **Jenkins Tests**:  
   * Checked syntax with jenkins-pipeline-linter-connector/VS Code plugin.  
   * Ran stages step by step (`Clone`, `Generate Config`, etc.).  
   * Used Replay for quick fixes.  
   * Verified artifacts (`Doxyfile`, `doc.tar.gz`, `warnings.csv`) after runs.

---

## How did you test repoC Python?

1. **Manual Test**: Ran script with real `doxygen-warnings.log` and checked `warnings.csv`.  
2. **Automated Tests**: With **pytest**:  
   * Normal case with valid warnings.  
   * Edge cases: empty/no warnings/broken lines.  
   * Error handling for missing file.

---

## Why use Git LFS for binaries?

Git is good with text but inefficient with binaries. Large files make repos heavy and slow.  

**Git LFS** stores small pointers in Git and the real binaries on a separate server.  
* Repo stays small and fast.  
* Big files downloaded only when needed.  
* Normal Git workflow remains the same.

---
## RepoA url: 
https://github.com/thixpin/grpc


## How to adjust this repository to support LFS?

1. Install: `git lfs install`  
2. Track files:  
   ```bash
    git lfs track "*.dll"
    git lfs track "*.so"
   ````

3. Commit and push `.gitattributes` and binaries.

---

## Alternatives

* **Artifact Repositories** (Nexus, Artifactory): This is what most companies use. Instead of saving compiled programs in Git, the CI/CD pipeline builds the program and uploads it to a special server called an artifact repository. This keeps your source code repository clean and separate from the finished products. It's a much better system for managing the output of your builds.
* **Cloud Storage** (S3, GCS): If you have very large files like videos or datasets, you can store them in a cloud storage service. Your Git repository would then only contain a small script or configuration file that knows how to download the correct file from the cloud when needed.

---

