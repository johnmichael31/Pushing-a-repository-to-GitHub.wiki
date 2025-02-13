Pushing a repository to GitHub involves these steps:

### **Step 1: Initialize Git (if not already initialized)**
If you haven't already, navigate to your project folder and initialize Git:

```bash
cd /path/to/your/project
git init
```

### **Step 2: Add and Commit Your Files**
Add your project files to the staging area:

```bash
git add .
```

Commit the changes:

```bash
git commit -m "Initial commit"
```

### **Step 3: Create a New Repository on [GitHub](https://github.com/)**
1. Go to [GitHub](https://github.com/).
2. Click the **"+"** icon in the top right and select **"New repository."**
3. Give your repository a name, set it to public or private, and click **"Create repository."**

### **Step 4: Add GitHub Remote**
Copy the repository URL from GitHub and add it as a remote:

```bash
git remote add origin https://github.com/your-username/your-repo.git
```

Verify the remote:

```bash
git remote -v
```

### **Step 5: Push Your Code to GitHub**
If this is the first push, use:

```bash
git push -u origin main
```

For subsequent pushes:

```bash
git push origin main
```
Here are the basic Git commands you need to know:  

### **1. Setup & Initialization**  
```bash
git init  # Initialize a new Git repository  
git clone <repo_url>  # Clone an existing repository  
```

### **2. Staging & Committing**  
```bash
git add .  # Add all changes to staging  
git commit -m "Commit message"  # Commit changes  
```

### **3. Branching**  
```bash
git branch  # List all branches  
git branch <branch_name>  # Create a new branch  
git checkout <branch_name>  # Switch to a branch  
git checkout -b <branch_name>  # Create and switch to a new branch  
```

### **4. Pushing & Pulling (Remote Repos)**  
```bash
git remote add origin <repo_url>  # Link to remote repo  
git push -u origin main  # Push changes to remote (first time)  
git push origin main  # Push changes  
git pull origin main  # Pull latest changes  
```

### **5. Checking Status & Logs**  
```bash
git status  # Show current status  
git log  # View commit history  
```

### **6. Undoing Changes**  
```bash
git reset --hard HEAD~1  # Undo last commit (DANGER: Deletes changes)  
git checkout -- <file>  # Discard changes in a file  
```

These are the most essential Git commands to get started! 🚀