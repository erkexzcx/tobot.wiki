# Player

Obviously you need a player. Perform the following to avoid unexpected bot errors and have nicer experience:
* `Ijungti/Isjungti leidima siulyti mainus` - disabled (**this is a MUST**)
* `Pranesimas apie barono atvykima` - disabled
* `Pranesimas apie feja` - disabled
* `Grafiniu ikonu ir paveiksleliu rodymas` - disabled

# Telegram

Create Telegram bot using [BotFather](https://core.telegram.org/bots). It will provide you with `api_key`. Now you need a `chat_id`, which is representation of either a group chat (if bot is added to a group chat) or your own personal chat with bot. Send a message in a chat with bot that starts with `/`, e.g. `/hi`.

Now open below link in your browser, replacing `<api_key>` with your real `api_key`:
```
https://api.telegram.org/bot<api_key>/getUpdates
```

Now with CTRL+F find `"chat":{"id":` and the number that goes after this text is your `chat_id`. Yes, it can be with a minus sign as well.

**Tip**: **I highly suggest** you to change bot chat's notification tone in Telegram app (it's possible to do in official & latest Telegram Android application), so you know that such notifications couldn't be ignored.

# Configuration file

See [example file](https://github.com/erkexzcx/tobot/blob/master/config.example.yml).

## Telegram

See above on how to find below IDs/tokens:
```yaml
telegram:
  api_key: 1234567890:6xYrZZ2s_jrki5qgr8OxVBS566z2ZGF4Co7
  chat_id: 123456789
```

## Settings

These settings represent default settings (if not overriden in `players` section) that are applicable to every player in `players` section:

```yaml
settings:

  # Default address for tob.lt server. Should be left unchanged unless you are using reverse proxy. Must not end with slash.
  root_address: http://tob.lt

  # Default user agent. Suggestion to update to your browser's user agent to avoid using below one.
  user_agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/74.0.3729.169 Safari/537.36

  # Open terminal/CMD and run `ping -c 50 tob.lt` from your server. Wait until it completes and find "min/avg/max" RTT times and enter rounded "min" value below. It's used to compensate latency between your server and tob.lt server.
  min_rtt: 51ms

  # Below option allows you to become offline at random intervals for random durations.
  become_offline:
    enabled: false # You can disable or enable it
    every: 1h,2h   # Go to sleep after the random duration, which is from "1h" to "2h" (e.g. 1h 15min).
    for: 30m,60m   # Sleep for random interval, which is from "30m" to "60m" (e.g. "40m").
  randomize_wait:         # Add additional wait before each click. This allows bot to click more human-like.
    enabled: true         # You can disable or enable it
    wait_val: 0ms,4000ms  # Wait for a random duration, between "0ms" to "4000ms" (e.g. 2450ms)
```

## Players

These settings represents your player(s). You can have as many players as you'd like.

You can use single account only:

```yaml
players:

    # Nick value is taken from any URL
  - nick: mythirdaccount

    # Pass value is taken from any URL
    pass: 68nSnf3WZ4EyKbTWqedhahXrPKTQy3DSUaimmLjWbSXYHGneqae9

    # Path to a folder containing activities (can be relative or can be full path)
    activities_dir: ./activities/mycustom
```

Or you can level up multiple accounts at the same time, overriding only specific sections of default `settings` section:

```yaml
players:
  - nick: mysuperaccount
    pass: va6T5kr1dcDPl0YiT0Q0ZvZbPeQr5qr812qhki5V49ay4SmowqRw
    activities_dir: ./activities/day1
    settings:
      randomize_wait:
        enabled: false
      become_offline:
        enabled: true
        for: 15m,30m
  - nick: myanotheraccount
    pass: ReP982BbrR8NZRF43GxgJC34niv8HHva4eUP7vMxVhCR3AHncbT8
    activities_dir: ./activities/day2
    settings:
      become_offline:
        enabled: false
  - nick: mythirdaccount
    pass: 68nSnf3WZ4EyKbTWqedhahXrPKTQy3DSUaimmLjWbSXYHGneqae9
    activities_dir: ./activities/mycustom
```

Note that 20-30 players at once impacts server performance, so don't abuse.

# Activities

Activity is a single folder that contains special `yaml` files that describe what routines should player (bot) to perform.

Examples:
* https://github.com/erkexzcx/tobot/tree/master/activities/day1 Advanced example (note the `reikalavimai.txt` for required items before using it).
* https://github.com/erkexzcx/tobot/tree/master/activities/vartai A more straightforward example
* https://github.com/erkexzcx/tobot/tree/master/activities/kartuves Dank example, don't abuse pls

Basically it works like this:
1. Program searches for files that matches `*.yml` pattern. It ignores all the files that start with `_` (e.g. `_abc.yml`) and executes them in _alphabetical order_, hence the reason of `00_` at the beginning of each file.
2. When bot completes the YAML file, it will execute the second one. Once it completes the last YAML file, it will start over again from the first one.
3. Each `_module` task inside the YAML file has 2 types of endings:
    * Successfully completed. Bot will repeat the same task again.
    * Unsuccessfully completed (e.g. inventory full). After such ending bot moves to the next task. Note that "unsuccessfully completed" does not mean player banned, no required tool or level is too low. In such case you will get an error and a message via Telegram bot.

To show an example, create directory `myactivities` and inside of it create only a single YAML file named `00_wood.yml`:
```yaml
name: Kirtimas, lanku gaminimas, pardavimas
tasks:

  - _module: kirtimas
    item: MA1

  - _module: gaminimas_lankai
    item: L1

  - _module: parduotuve
    action: parduoti
    item: L1
```

If you set `activities_dir: myactivities`, bot will use this activity and since it has only a single YAML file, it will use this file over and over again. Here is what will happen:
1. Player will keep hitting `MA1` tree (Alksnis) until it cannot (no space in inventory).
2. Player will craft `L1` (Alksnio lankas) until it cannot (no more wood left in inventory).
3. Player will sell all `L1` (Alksnio lankas) in the main shop.
4. Since there is no other YAML file in the directory, it will start over again the same YAML file.

There is additional `_count` field available which specifies of how many times would you like bot to successfully perform the action. For example, hit only 5 "Alksnis" and move to the next task:
```yaml
  - _module: kirtimas
    _count: 5
    item: MA1
```
`_count` field is applicable to all activities. Note that bot might end the current task if it get's unsuccessful ending (e.g. you asked to hit 5 trees, but after hitting 2 trees it ran out of inventory space and therefore ending after 2 times only).

You might wonder about `_module` field - it's basically a separate module doing it's own thing and having it's own configuration. See [full list of modules](https://github.com/erkexzcx/tobot/tree/master/module), open each folder and you can find module-specific documentation.