Welcome to the 1ères Commandes-Git wiki

`git config --global user.name "Your Name"`
`git config --global user.email "youremail@domain.com"`

cd <répertoires>
git init
git clone (url)
`git add (file names)`
`git commit -m "(committed message)`
`git push -u origin <main>  `

`git clone https://tokenhere@github.com/user_name/repo_name.git`
`(git remote add origin main (url) >No)`
`git push -u origin main `

Installer GitHub CLI :
`sudo apt install gh`

`_Tuto gh auth_`
`_Solution si gh auth login n'est pas reconnu _`

`_type -p curl >/dev/null || sudo apt install curl -y_`
`_curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg_`
`_sudo chmod go+r /usr/share/keyrings/githubcli-archive-keyring.gpg_`
`_echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null_`

`sudo apt update`
`sudo apt install gh -y`
`gh auth login`
`gh repo list <username>`
`gh repo create julaleji/Premieres-Commandes-Git --public`
`gh repo delete julaleji/1-res-Commandes-Git --yes`




