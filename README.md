
"# git lab" 

# git-lab1

git config --global user.name "HamsikaGopinath"
git config --global user.email "hamsikagopinath@gmail.com"
mkdir git-lab1
cd git-lab1
git init
echo "# git lab" >README.md
echo "hello git" > app.txt
git add .
git commit -m "initial commit"
git log --oneline
git remote add origin https://github.com/HamsikaGopinath/git-lab1.git
git branch -M main
git push -u origin main
git pull origin main --allow-unrelated-histories
git add README.md
git commit -m "Resolve README merge conflict"
git push -u origin main
git clone https://github.com/HamsikaGopinath/git-lab1
git fetch origin
git pull origin main
type README.md
git checkout -b feature-login
echo "login feature" >login.txt
git add .
git commit -m "add login feature"
git checkout main
git merge feature-login
echo "Temporary change" >> app.txt
git commit -am "Wrong commit"
git reset --soft HEAD~1
git reset --hard HEAD
git rm login.txt
git commit -m "Delete login file"
git push origin main
