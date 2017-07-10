To set up Meetling on Debian jessie, do the following:

```sh
# Install system requirements
sudo sh "echo deb https://deb.nodesource.com/node_8.x jessie main > /etc/apt/sources.list.d/nodejs.list"
wget -O- https://deb.nodesource.com/gpgkey/nodesource.gpg.key | sudo apt-key add -
sudo apt update
sudo apt install python3-pip nodejs redis-server git

# Get Meetling
git clone https://github.com/NoyaInRain/meetling.git
cd meetling

# Install dependencies
make deps

# Run Meetling
python3 -m meetling
```