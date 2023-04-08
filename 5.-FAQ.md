# How do I hide my IP using reverse proxy?

One can avoid getting your valid accounts from being banned, deleted or IP banned. For this to work you will need 2 (Linux) servers each with it's own public IP. I can recommend Linode provider and 2 "shared CPU" cheapest instances.

The architecture is like this:
* Primary server will host `tobot` instance.
* Secondary server would only host a reverse-proxy application, which forwards your requests to tob.lt (therefore hiding your IPs and exposing only your secondary server's IP address).
* Primary server communicates with tob.lt server directly for your _primary_ accounts.
* Primary server communicates with secondary server for your _secondary_ accounts.
* Some worker accounts will be created, accessed and managed **only** using secondary server's address. And I mean you will access your worker accounts only using URL like this `http://<secondary_server_ip>/zaisti.php?id=&nick=asdf&pass=asdf` instead of `http://tob.lt/zaisti.php?id=&nick=asdf&pass=asdf`.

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
      root_address: http://<secondary_server_ip>
      user_agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/47.0
  - nick: worker2
    pass: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    activities_dir: ./activities/day1
    settings:
      root_address: http://<secondary_server_ip>
      user_agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/47.0
  - nick: worker3
    pass: aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa
    activities_dir: ./activities/day1
    settings:
      root_address: http://<secondary_server_ip>
      user_agent: Mozilla/5.0 (Windows NT 6.1; Win64; x64; rv:47.0) Gecko/20100101 Firefox/47.0
```

Above configuration was battle-tested with 30 players at once. Only the players that were created & accessed by reverse-proxy were deleted in a matter of weeks (maybe admin noticed the influx of 30 new users?), but not the valid/main accounts, which were accessed directly (by using [tob.lt](http://tob.lt/)).

# What moderators can see?

* In "Topai" players list, they can see additional info (total clicks, auto clicks, manual clicks) next to player's name. E.g. `200v auto, 317v click`. Fairly easy to see who is likely using bot. Same when you click on player, near today's clicks count.
* "Mod logs" - **list** of (a) who deleted themselves, (b) who got banned + reason and (c) who purchased mod status.
* "Mainu logai" - **list** of all exchanges between players.
* "Pervedimu logai" - **list** of all pinigai/kronos transfers between players.
* Each player's:
    * All PMs (literally, including system messages).
    * All "Mainu logai".
    * All "Pervedimu logai".
* Moderators have private chat where they can discuss things like suspicions about players.

# What moderators can't see?

* Dropped & Picked items from "Šiukšlynas". Should be effective way to transfer items between accounts.

Note that there are things like "Žaidėjų daiktų turgus", "kronos" -> "Pirkti daiktu", "Žaidėjų santaupų keitykla" and all of these also have logs, but basically nobody looks into them anyway.

# What are general recommendations for this bot?

Below are my tips on how to avoid ban _in the long term_:
* Do not do more than ~3000, or even ~2000 clicks a day. Use combination of `randomize_wait`, `become_offline` and cronjob (e.g. start tobot service at 8AM and stop at 6PM). This avoids suspicions from the moderators. Anything above 3000 will not matter to them because all other players only achieve this amount of clicks using "automatiniai veiksmai".
* If you got checked by a moderator more than twice, reduce amount of clicks you do per day. E.g. from 3000 to 2500 by tuning `randomize_wait` and `become_offline` because you are suspicious!
* Do not use reverse-proxy & "worker accounts" to supply your main account(s) because everything is logged, except "Siukslynas", which makes it super inefficient.
* At the beginning make sure you level up all skills at the same time. Once you got about 10 000 at each skill, feel free to focus on a single level as nobody seem to care afterwards.

Also here is additional information to help you avoid getting banned:

* Game is storing each player's IP. If you get banned, finx (owner of the game) might delete all your accounts matching your IP. My educated guess (from practical experience) is that the game does not store history of IPs, but only the last used public IP.
* Moderators would ban you (without a warning) if you level up only one level at a time.
* Moderators would ban you if you level up (all levels) for prolonged period of time. I've got ban & account deleted after non stop clicking for ~28h, even when I replied to every single moderator...
* Some moderators even compare if click intervals are identical (by simply refreshing and checking value of time since last click) to confirm whether you are bot. `randomize_wait` was created for this reason.

# What are typical ban durations?

This is what moderators see before banning players:

```
[*] Uz tiesiogine reklama, kokiu nors zaidimo klaidu naudojimasi, uz apsimetinejima administracija: 9999 min
[*] Uz netiesiogine reklama, pvz.: jei vienas zaidejas paklausia kazkokio adreso, o kitas zaidejas jam VIENAM per PM paraso ta adresa: 600 min
[*] Uz varyma ant zaidimo ir zaideju: 180-600 min
[*] Uz rasyma forume ne i tema ar temos kurima vienam asmeniui: 300 min
[*] Uz pasaliniu dalyku pardavinejima ir uz prasyma siusti sms: 1200 min
[*] Uz nicku pardavinejima, pirkima, mainus, uz kronu mainus tarp pasauliu, kronu skolinima, skolinimasi ir pan: 3000 min
[*] Uz GM naudojima: 1800 min
[*] Kitais atvejais sprendziate jus. Tik nepersistenkite...
```

# How does anti-advertisement work?

If you send a message like `Nemokamas autokelejas: github erkexzcx/tobot` it will:
* Automatically bans you
* Sends PM to all of the moderators, stating your message and a button to unban you.
* Moderators either unban you or leave you banned.

What worked for me: `botas github erkexzcx/tobot` (probably no `nemokamas` keyword?).

# Can you read other mod messages while being a mod?

Yes, you can, even other moderators, but messages sent to finx are hidden, aka `» @finx: *** Zinute nerodoma ***`.

# Most profitable skill

It's `Medkirtyste`. Once you reach Medkirtyske level 5000000, you can chop `Eukaliptas` tree which converts to $500000 per click (1 krona per 54 sec if 1 click takes 3 seconds). Nothing else is that profitable.

# Ratio of other required levels

It's `20:1`.

In order to chop `Eukaliptas` tree (medkirtyste level 5 000 000 required), all your other levels need to be at least 250 000.
