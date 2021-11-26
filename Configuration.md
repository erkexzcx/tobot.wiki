# Telegram

Create Telegram bot using [BotFather](https://core.telegram.org/bots). It will provide you with `api_key`. Now you need a `chat_id`, which is representation of either a group chat (if bot is added to a group chat) or your own personal chat with bot. Send a message in a chat with bot that starts with `/`, e.g. `/hi`.

Now open below link in your browser, replacing `<api_key>` with your real `api_key`:
```
https://api.telegram.org/bot<token>/getUpdates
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
