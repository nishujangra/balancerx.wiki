# Getting Started with the balancerx

## How can you install this in your system:

### Method 1: Install from Debian Package (Recommended)

```sh
# Download the latest release
wget https://github.com/nishujangra/balancerx/releases/latest/download/balancerx.deb

# Install the package
sudo dpkg -i balancerx.deb

# Start the service
sudo systemctl start balancerx

# Enable auto-start on boot
sudo systemctl enable balancerx
```

### Method 2: Build from Source

```sh
# Clone the repository
git clone https://github.com/nishujangra/balancerx.git
cd balancerx

# Build the binary
go build -o build/balancerx main.go

# Run directly
./build/balancerx -config=config.yaml
```