## Tips, keybindings, ideas...

#### Image of color settings
[![settings](http://weechat.arza.us/weechat-color-settings-small.png)](http://anti.teamidiot.de/static/nei/*/Code/WeeChat/weechat-color-settings.png)
## Keybindings

#### Modify a key binding

	/key bind meta-+ /input insert /bind\x20; /input grab_key_command

#### Scroll an hour up/down (alt-shift-p/n)

	/key bind meta-P /window scroll -1h
	/key bind meta-N /window scroll +1h


## Filter

#### Filter nick changes in which only letter case changes

	/filter add changesamenick * irc_nick ^(\S+) is now known as \1$

#### Filter join/left/quit/nick messages in backlog (for english only!)

	/filter add backlogtidy * logger_backlog ^\S+ \(\S+\) has (joined|left|quit) |^\S+ is now known as \S+$


## Miscellaneous

#### Go to cursor mode on the last chat line

	/cursor go status ; /cursor move up ; /cursor move area_right ; /cursor move up ; /cursor move up
	
#### Swap two non-active windows

	/window swap -window 2 right

#### Add colors to places without a dedicated color setting

	/eval /set weechat.look.hotlist_prefix "${color:red}H: "

#### Use normal nick suffix in same nick prefix

	/eval /set weechat.look.prefix_same_nick ${color:${weechat.color.chat_nick_suffix}}${weechat.look.nick_suffix}

#### Backup weechat configs

	tar --exclude ~/.weechat/logs -acvf ~/weechat-backup-$(date +%y-%m-%d).tar.gz ~/.weechat
	/exec -sh -bg tar --exclude ~/.weechat/logs -acvf ~/weechat-backup-$(date +%y-%m-%d).tar.gz ~/.weechat

#### Autostart tmux + WeeChat
```
## Environment
# To avoid having to type absolute paths, append output of `printf "$PATH"`
PATH=
# Locale you wish to use
LANG=fi_FI.UTF-8
# Timezone
TZ=Europe/Helsinki

# The actual autostart magic
@reboot sleep 500 && tmux -2u new-session -s auto -d && tmux send -t auto weechat ENTER
```

-    `@reboot` = tell cron to do this on reboot
-    `sleep 500` = the shell where I intent to use this primarily is using NFS and I think it’s reasonable to expect everything to be mounted in five minutes.
-    `tmux -2u` = force enable 256 colors & UTF-8
-    `new-session -s auto -d` = start a new session with name `auto` (as in automatically started) and detach it
-    `tmux send -t auto weechat ENTER` type `weechat` to tmux session named auto and press ENTER to execute it.


#### Aggregate old logs
- I assume logger.file.mask="$plugin.$name/%Y/%m/%d.log"
- Clean up per day logs manually *after* this script has run successfully
- Have backups, be careful and improve this script :)
```
cd ~/.weechat/logs/
for ITEM in */ ; do
        for YEAR in $(seq 2014 2017) ; do
                test -d "$ITEM/$YEAR" || continue
                test -f "$ITEM/$YEAR.log" && continue
                echo -n "${ITEM%%/*} :: $YEAR ::       " >&2
                for MONTH in $(seq  -f "%02.0f" 1 12) ; do
                        test -d "$ITEM/$YEAR/$MONTH" || continue
                        echo -n -e "\b\b\b\b\b\b$MONTH :: " >&2
                        for DAY in $(seq -f "%02.0f" 01 31) ; do
                                test -f "$ITEM/$YEAR/$MONTH/$DAY.log" \
                                        && cat "$ITEM/$YEAR/$MONTH/$DAY.log"
                        done
                done > "$ITEM/$YEAR.log"
                echo -e "\b\b\b\b\b\bdone ($(du -h "$ITEM/$YEAR.log" |sed -e 's,\s.*,,'))" >&2
        done
done

```