> Welcome to the 1ères Commandes-Git wiki

git config --global user.name "Your Name"
git config --global user.email "youremail@domain.com"
git config --global core.editor vim
git config 
global merge.tool vimdiff

cd <répertoires>
git init
git remote add origin https://github.com/julaleji/bacasable.git
git add (file names)
git commit -m "(committed message)
git push -u origin <main> 

error :
git remote set-url origin https://github.com/julaleji/bacasable.git
git pull origin main --rebase

git push -u origin <main> 


Branche : 
git branch
git add .
git commit -m "xx"
git push -u branchename

git branch -d brancheTest (supprimer une branche)
git branch -D brancheTes (supprimer une branche déjà modifié)

Issue et pull request
git checkout --theirs README.md.
git checkout --ours README.md.


git clone git@github.com:OpenClassrooms-Student-Center/7162856-G-rez-Git-et-GitHub.git

Corriger les erreurs

Faire une remise 
//fichier que l'on souhaite stocker pour l'enregistrer dans un autre endroit

git status 
git stash 
git stash list
git stash apply stash@{0}
git log 
git reset --hard HEAD^
git branch branch1
git checkout branch1


git --amend : permet de modifier le dernier commit.


git add FichierOublie.txt
git commit --amend --no-edit

Corrigez vos erreurs sur votre dépôt distant

git reset --hard ca83a6df

    git revert HEAD^ permet d'annuler un commit en créant un nouveau commit.

    git reset est une commande puissante. Elle peut être appliquée de 3 façons différentes (--soft; --mixed; --hard).

    La commande git merge produit un conflit si une même ligne a été modifiée plusieurs fois. Dans ce cas, il faut indiquer à Git quelle ligne conserver.

    git reset permet de revenir à l'état précédent sans créer un nouveau commit.

    git revert permet de revenir à l'état précédent en créant un nouveau commit.

git reflog : énumérer les actions anciennes
git checkout <nom de l'identifiant>

git blame file.txt

git cherrypick

git show --name-only <commit-hash>
git ls-files
git status --untracked
git status -s
git diff --name-only
git show --name-only <commit-hash>
gh repo clone <user>/<repo>
cd <repo>
ls -R

Message commit erroné 
git commit --amend -m "Votre nouveau message de commit"

Sur branch2, dans le fichier “monfichier”, ligne 10, nous avons “titre !”.
Oubli d'un fichier dans un commit
git add fichier
git commit --amend --no-edit

Annuler un commit sur la branch public
git revert HEAD^
git revert  pour annuler des changements apportés à une branche publique, 
git reset  pour faire de même, mais sur une branche privée. 


    git stash permet de mettre de côté le développement en cours ;

    git stash pop permet de récupérer ce qui a été stashé ;

    git bisect (et ses options start, good, bad, reset) sert à identifier un commit problématique en parcourant l’historique ;

    git revert permet de créer un nouveau commit qui contient l’inverse du commit concerné, ce qui revient à annuler l’effet de ce dernier.




gh repo clone <user>/<repo> 
 gh repo create
`gh repo view
 gh repo fork 
gh repo list 

gh pr create
gh pr view 
gh pr list
gh pr checkout <number>
gh pr merge

gh issue create 
gh issue view <number> 
gh issue list
gh issue close <number>

> *     gh workflow list 
> *     gh run list
gh run view <id> 
gh run rerun <id> 

gh auth login 
gh auth logout 
gh auth status 

gh gist create``
gh gist list ``
gh alias` set <alias> '<command>' 
gh help`

gh pr list --state merged : Liste les PR fusionnées.`
gh issue list --label bug : Liste les issues avec le label "bug".




