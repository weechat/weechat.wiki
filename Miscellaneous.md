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
@reboot sleep 500 && tmux -2u new-session -s auto -d weechat
```

-    `@reboot` = tell cron to do this on reboot
-    `sleep 500` = the shell where I intent to use this primarily is using NFS and I think it’s reasonable to expect everything to be mounted in five minutes.
-    `tmux -2u` = force enable 256 colors & UTF-8
-    `new-session -s auto -d weechat` = start a new session with name `auto` (as in automatically started), detach it and run command `weechat` in it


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

## text_item.py examples, create your own items.

#### show status of global filter AND filter per buffer (item name: 'filter_item')

	/set plugins.var.python.text_item.filter_item "!all|*filters* ${if:${info:filters_enabled}==1?${color:yellow}F:${color:243}F}${if:${buffer.filter}==1?${color:yellow}@:${color:243}@}"

#### show number of relay clients (item name: 'relay_count')

	/set plugins.var.python.text_item.relay_count "all|relay_client_* ${info:relay_client_count,connected}"

#### show different text for away (item name: 'my_away')

	/set plugins.var.python.text_item.my_away "!all|buffer_switch ${if:${away}!=0?${color:gray}zZzZ}"

#### show terminal size (item name: 'dimension')

	/set plugins.var.python.text_item.dimension "all|signal_sigwinch width: ${info:term_width} height: ${info:term_height}"

#### replace the original 'scroll' (-MORE-) item  (item name: 'my_scroll')
	/set plugins.var.python.text_item.my_scroll "!all|window_scrolled ${window.scroll.lines_after}"