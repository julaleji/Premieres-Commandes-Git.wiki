> Welcome to the 1ères Commandes-Git wiki

> * ```git config --global user.name "Your Name"```
> * ```git config --global user.email "youremail@domain.com"```
> * git config --global core.editor notepad++
> * git config 
* > --global merge.tool vimdiff

> * ``cd <répertoires>``
> * ``git init``
> * ``git clone (url)``
> * ```git add (file names)```
> * ```git commit -m "(committed message)```
> * ```git push -u origin <main>  ```

> * ```git add (file names)```
> * ```git commit -m "(committed message)```
> * ```git clone https://tokenhere@github.com/user_name/repo_name.git```
> * ```git push -u origin main ```

> * ```sudo apt install gh```
> * ```_type -p curl >/dev/null || sudo apt install curl -y_```
> * ```_curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg_```
> * ```_sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg_```
> * ```_echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null_```

> * ```sudo apt update```
> * ```sudo apt install gh -y```
> * ```gh auth login```
> * ```gh repo list <username>```
> * ```gh repo create julaleji/Premieres-Commandes-Git --public```
> * ```gh repo delete julaleji/1-res-Commandes-Git --yes```
> *  
> * ```ls -R```
> * ```cd <répertoire>```
> * ```cat <fichier>```

ssh-keygen -t ed25519 -C "jdo@testCleSsh@exo.com
<empty>=enter
/home/mha/.ssh/id_ed25519.pub

git show --name-only <commit-hash>
git ls-files
git status --untracked
git status -s
git diff --name-only
git show --name-only <commit-hash>
gh repo clone <user>/<repo>
cd <repo>
ls -R

ls -al ~/.ssh
ssh-keygen -t ed25519 -C "your_email@example.com"
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub

ssh -T git@github.com

git remote set-url origin git@github.com:<username>/<repository>.git
git remote -v




> *     gh repo clone <user>/<repo> 
> *     gh repo create
> *    `gh repo view
> *     gh repo fork 
> *     gh repo list 

> *     gh pr create
> *     gh pr view 
> *     gh pr list
> *     gh pr checkout <number>
> *     gh pr merge

> *     gh issue create 
> *     gh issue view <number> 
> *     gh issue list
> *     gh issue close <number>

> *     gh workflow list 
> *     gh run list
> *     gh run view <id> 
> *     gh run rerun <id> 

> *     gh auth login 
> *     gh auth logout 
> *    `gh uth status 

> *     gh gist create``
> *     gh gist list ``
> *     gh alias` set <alias> '<command>' 
> *     gh help`

> *     gh pr list --state merged : Liste les PR fusionnées.`
> *     gh issue list --label bug : Liste les issues avec le label "bug".




