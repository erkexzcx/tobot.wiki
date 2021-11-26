# Install dependencies

## Golang

See https://go.dev/doc/install

**Note**: Most of the "stable" distros (e.g. Ubuntu, RockyLinux) allows you to install Golang from their official repositories, but the Golang is so outdated that you might not be able to build the `tobot` project. Please uninstall any existing Golang installation and install from the link given above.

Test if it works:
```
$ go version
go version go1.17.1 linux/amd64
```

## Other packages

Install below packages:
* Ubuntu/Debian: `apt install tesseract-ocr tesseract-ocr-lit libtesseract-dev gcc g++ git`
* Fedora/RHEL: `dnf install tesseract tesseract-langpack-lit tesseract-devel gcc g++ git`

# Build

Use below commands to build binary:

```bash
# Download tobot
git clone https://github.com/erkexzcx/tobot.git

# Change Directory to tobot
cd tobot

# In case you need to re-download, just pull latest code
git pull

# Build binary
go build -ldflags="-s -w" -o tobot ./cmd/tobot/main.go

# Verify binary
./tobot -help
```

# Configure & Start

