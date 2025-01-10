ssh-keygen -t ed25519 -C "your_email@example.com"
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
nano /home/mha/.ssh/id_ed25519.pub
ssh -T git@github.com
ls -al ~/.ssh