# Avoid getting banned

You can avoid (or reduce chances) of getting banned by familiarizing yourself how moderators find out that you are using bot:

* The most popular way to check if you are bot is for moderator to ask you a question via PM like "Tikrinu 9999v parasyk zodi medis". Failure to reply will lead to account removal and in some cases IP ban. There is no reliable method to automate replies, however, I have some funny success stories with this. :)
* Moderators can see your PM, so instead of trading items or transferring, better drop to "Siukslynas" and pick from the other account. Can't confirm if moderators are unable to see such activities, but I've never got banned by using this method.
* Moderators would ban you (without a warning) if you level up only one level at a time.
* Moderators would ban you if you level up (all levels) for prolonged period of time. I've got ban & account deleted after non stop clicking for ~28h, even when I replied to every single moderator...
* Your player is storing your public IP, therefore it's likely that your other (valid) accounts will be deleted/banned as well. See below on how to avoid this.
* Use `randomize_wait` to avoid identical click intervals. Some moderators also check if your clicks are consistent for confirmation whether you are bot or human.

# Hide public IP using reverse proxy

One can avoid getting your valid accounts from being banned, deleted or IP banned. For this to work you will need 2 (Linux) servers each with it's own public IP. I can recommend Linode provider and 2 "shared CPU" cheapest instances.

The architecture is like this:
* Primary server will host `tobot` instance and communicate with (a) tob.lt server and (b) secondary server.
* Secondary server will forward traffic from your primary server to tob.lt. Point is - tob.lt server will always see your secondary server's IP but not your internet's or primary server's IP.
* Some worker accounts will be created, accessed and managed **only** using secondary server. And I mean you will access your worker accounts only using URL like this `http://123-123-123-123.ip.linodeusercontent.com/zaisti.php?id=&nick=asdf&pass=asdf` instead of this `http://tob.lt/zaisti.php?id=&nick=asdf&pass=asdf`.

On your secondary server, install `nginx` and add/replace below configuration part in `/etc/nginx/nginx.conf`:
```
  upstream tob {
    server 194.135.91.53;
    keepalive 10000;
  }

    server {
        listen       80;
        listen       [::]:80;
        server_name  _;

        # Gzip Settings
    gzip on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_vary on;
    gzip_types
        text/css
        text/plain
        text/javascript
        text/html
        application/javascript
        application/json
        application/x-javascript
        application/xml
        application/xml+rss
        application/xhtml+xml
        application/x-font-ttf
        application/x-font-opentype
        application/vnd.ms-fontobject
        image/svg+xml
        image/x-icon
        application/rss+xml
        application/atom_xml;

        location / {
                proxy_set_header Host "tob.lt";
                proxy_set_header Referer "";
                proxy_set_header Accept-Encoding "*/*";
                proxy_pass http://tob;
                proxy_buffering off;

                proxy_http_version 1.1;
                proxy_set_header Connection "";
                proxy_read_timeout     300;
                proxy_connect_timeout  300;
        }
    }

```
As always, enable & start:
```
systemctl enable --now nginx.service
```
It's a bit off the topic, but in Fedora 35 you will need to disable selinux (set to `permissive`) this setup to work as well as disable/whitelist firewall (in this case, it's `firewalld`).

Then here is the example `tobot` configuration:
```yaml
telegram:
  api_key: 1234567890:asdfasdfasdfasdfasdfasdfasdfasdfasd
  chat_id: 098765432

# Default settings:
settings:
  root_address: http://tob.lt
  user_agent: Mozilla/5.0 (Macintosh; Intel Mac OS X x.y; rv:42.0) Gecko/20100101 Firefox/42.0
  min_rtt: 22ms
  become_offline:
    enabled: false
    every: 1h,2h
    for: 30m,60m
  randomize_wait:
    enabled: false
    wait_val: 0ms,5000ms

players:

  # Valid players that you do not want to get banned
  - nick: player1
    pass: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    activities_dir: ./activities/vartai
  - nick: player2
    pass: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    activities_dir: ./activities/demonas

  # Worker players that you do not mind to get them banned
  - nick: worker1
    pass: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    activities_dir: ./activities/day1
    settings:
      root_address: http://123-123-123-123.ip.linodeusercontent.com
      user_agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/47.0
  - nick: worker2
    pass: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    activities_dir: ./activities/day1
    settings:
      root_address: http://123-123-123-123.ip.linodeusercontent.com
      user_agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/47.0
  - nick: worker3
    pass: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    activities_dir: ./activities/day1
    settings:
      root_address: http://123-123-123-123.ip.linodeusercontent.com
      user_agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/47.0
```

Above configuration was tested with up to 30 players at the same time. Spoiler - tob.lt noticeably slows down when all of them are performing actions. :D 