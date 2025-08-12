# BoilerPlates

### VIM

- Install `VIM-PLUG` with:
   - `curl -fLo ~/.vim/autoload/plug.vim --create-dirs     https://raw.githubusercontent.com/junegunn/vim-plug/master/plug.vim `
- Put `.vimrc` file in the home dir
- open `vim`, run `PlugInstall`

### Docker

- Installation:
```
# Install Docker
sudo apt-get update
sudo apt -y install apt-transport-https ca-certificates curl software-properties-common
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu bionic stable"
sudo apt update
sudo apt -y install docker-ce
# Install Docker-compose
sudo curl -L "https://github.com/docker/compose/releases/download/1.26.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

```

- Stop containers `sudo docker stop backend frontend` or `sudo docker stop $(sudo docker ps -a)`
- Remove all stopped containers: `sudo docker system prune -a`

### SSH

- `ssh-keygen -t ed25519 -C "spwhite1337@gmail.com"`
- `cat ~/.ssh/id_ed25519.pub` to present the hash for copy / paste
- test with `ssh -T git@github.com` (for example)
