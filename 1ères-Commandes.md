> Welcome to the 1ères Commandes-Git wiki

> * ```git config --global user.name "Your Name"```
> * ```git config --global user.email "youremail@domain.com"```

> * ``cd <répertoires>``
> * ``git init``
> * ``git clone (url)``
> * ```git add (file names)```
> * ```git commit -m "(committed message)```
> * ```git push -u origin <main>  ```

> * ```git clone https://tokenhere@github.com/user_name/repo_name.git```
> * ```(git remote add origin main (url) >No)```
> * ```git push -u origin main ```

> * ``Installer GitHub CLI :``
> * ```sudo apt install gh```

> * ```_Tuto gh auth_```
> * ```_Solution si gh auth login n'est pas reconnu _```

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


> *     ``gh repo clone <user>/<repo> ``
> *     ``gh repo create``
> *     ``gh repo view``
> *     ``gh repo fork ``
> *     ``gh repo list ``

> *     ``gh pr create``
> *     ``gh pr view ``
> *     ``gh pr list``
> *     ``gh pr checkout <number> ``
> *     ``gh pr merge .``

> *     ``gh issue create ``
> *     ``gh issue view <number> ``
> *     ``gh issue list``
> *     ``gh issue close <number>``

> *     ``gh workflow list ``
> *     ``gh run list``
> *     ``gh run view <id> ``
> *     ``gh run rerun <id> ``

> *     ``gh auth login ``
> *     ``gh auth logout ``
> *     ``gh uth status ``

> *     ``gh gist create``
> *     ``gh gist list ``
> *     ``gh alias` set <alias> '<command>' `
> *     `gh help`

> *     `gh pr list --state merged : Liste les PR fusionnées.`
> *     `gh issue list --label bug : Liste les issues avec le label "bug".`




