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
* Ubuntu/Debian: `apt install tesseract-ocr tesseract-ocr-lit libtesseract-dev gcc g++ git libleptonica-dev`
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

# Build/Rebuild binary
go build -ldflags="-s -w" -o tobot ./cmd/tobot/main.go

# Verify binary
./tobot -help
```

# Configuration

See [Configuration](https://github.com/erkexzcx/tobot/wiki/Configuration) for bot and player specific configuration.

# Starting

## Simple start

The most basic example per below:
```bash
cd tobot
./tobot -config config.yml
```

## Start as service

Most likely you want to start it as a service, so it additionally starts on server reboot. It can be achieved by creating a SystemD service file.

Create file `/etc/sytemd/system/tobot.service` as per below, replacing values to your needs:
```
[Unit]
Description=tobot service
After=network-online.target

[Service]
User=josh
Group=josh
WorkingDirectory=/home/josh/tobot
ExecStart=/home/josh/tobot/tobot -config config.yml
Restart=always
RestartSec=60

[Install]
WantedBy=multi-user.target
```

Then start & enable it:

```bash
systemctl daemon-reload
systemctl enable --now tobot.service
```

You can also start, stop or restart it anytime you need:
```bash
systemctl stop tobot.service
systemctl start tobot.service
systemctl restart tobot.service
```

Or you can even use below cronjob to automatically start in the morning and stop at the evening:
```
# Start at 7AM, stop at 7PM
0 7 * * * systemctl start tobot.service
0 19 * * * systemctl stop tobot.service
```

# Telegram

Telegram bot has the following purposes:
* Forward PM messages from other players to you via Telegram.
* Forward message replies from Telegram back to the players.
* Send you an errors (e.g. player banned).

Once any of your players receives a PM, such message is forwarded to your specified Telegram Chat (ID) via Telegram bot. Reply back to the player by replying to specific message. **IMPORTANT** - You need to **reply** to the bot's message (by swiping bot's message to the left so it allows you to **reply**) rather than simply sending a message to the bot.

By design, player is paused until reply from the user is received and it means that user cannot ignore bot's messages. Don't want to reply to the player? Just **reply** back with a text `/ignore` and your player will successfully unpause and continue clicking without sending any message.

Don't worry, typing a mistake (e.g. `/igore`) will not be sent to a player as anything that starts with `/` will be ignored. :)

**Tip**: **I highly suggest** you to change bot chat's notification tone in Telegram app (it's possible to do in official & latest Telegram Android application), so you know that such notifications couldn't be ignored.