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

💡 If your default branch is **"master"** instead of **"main"**, replace `"main"` with `"master"` in the command.

### **Step 6: Verify on GitHub**
Go to your repository on GitHub and check if your files are there.

