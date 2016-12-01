To set up Meetling on Debian (or a derivative like Ubuntu), do the following:

```sh
# Install system requirements
sudo apt-get install python3-pip npm nodejs-legacy redis-server git

# Get Meetling
git clone https://github.com/NoyaInRain/meetling.git
cd meetling

# Install dependencies
make deps

# Run Meetling
python3 -m meetling
```