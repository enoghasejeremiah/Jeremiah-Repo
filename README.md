# How To Configure Git 
Install and verify git  
-Download from https://git-scm.com/downloads  
```bash  
git --version  
``` 
---
## Configure your identity using the commands below
```bash  
git config --global user.name "Jeremiah Enoghase"  
```    
 ```bash  
 git config --global user.email "enoghasejeremiah@gmail.com)  
 ```  
 -Note to kindly use your name and email.      
---   
## Create a directory using the command
-mkdir directory name. for example  
```bash  
mkdir revision
```  
---  
## Open the directory using the command  
```bash  
cd revision  
```  
## Initialize the folder using the command  
```bash  
git init
```    
---
## Create a file and give it a name using the command  
```bash  Touch file1  
```
---
## Track the file using the command  
```bash  
git status  
```
---   
If the file is not being tracked, you can stage the file first and track again. Use the command below to stage the file  
```bash  
git add file1  
```  
  Or you can use the command below to stage more than one file  
  ```bash  
  git add . 
  ``` 
  ---  
  ## The next step is to commit the file  
  ```bash  
  git commit -m "initial commit"
  ```  
  ## log into git account and create a repository and follow the final steps provided in git hub to push from your terminal to github.
