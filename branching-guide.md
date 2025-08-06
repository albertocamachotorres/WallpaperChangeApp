# WPF Wallpaper Cahnger Project Branch Guide 

this guide tries to explaun how to use branches easily and effectively.
This way of working is intended for people who are not familiar with git and branching and wants to maintain their code cleaned and organised.

---
## 📁 Branch structure

- **`main`**: Main branch. contains the latest **stable** code.
- **`dev`**: develop branch. day by day development happens here
- **`feature/<nombre>`**: temporal branch for working on new functionalities.

---
 ##  🛠️ Workflow

### 1. Initialitalize the repository

```bash
git checkout main	 # switch to main branch
git pull origin main	 # make sure is up to date
git checkout -b dev	 # create and switch to dev branch
```
⚠️ Make sure that `main` is up to date before create the `dev` branch.

### 2. Daily work in `dev`
```bash
git checkout dev			# switch to dev branch

# make your changes in the project

git add .				# stage all changes
git commit -m "your message here"	# commit your changes
````
### 3. Create a new feature _(optional)_

```bash
git checkout -b feature/feature-name	# create and switch to a new feature branch

# work on your feature 

git add .				# stage all changes
git commit -m "your message here"	# commit your changes
```
When you finish your work in the feature branch, you can merge it back to `dev`:
```bash
git checkout dev		# switch back to dev branch
git merge feature/feature-name	# merge the feature branch into dev
```
### 4. Publish a stable version
Once you have finished your work in `dev` and you are ready to publish a new stable version, follow these steps:
```bash
git checkout main	# switch to main branch
git merge dev		# merge dev into main
git push origin main	# push changes to remote main branch
```

---

## 🧼 Best practices
- **Commit often**: Make small, frequent commits with clear messages. This makes it easier to track changes and revert if necessary.
- Maintain `main` branch clean: Only merge stable code into `main`. This ensures that `main` always contains a working version of the project.
- delete feature branches after merging: Once a feature branch has been merged into `dev`, delete it to keep the repository clean and organized.

---