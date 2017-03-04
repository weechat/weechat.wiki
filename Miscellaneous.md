## Tips, aliases, keybindings, ideas...

#### Image of color settings
![settings](http://anti.teamidiot.de/static/nei/*/Code/WeeChat/weechat-color-settings.png)


## Aliases

#### Set yourself away and detach

	/alias add /detach /away -all away; /exec -bg tmux detach
	
#### Fast-forward your buffer

	/alias add /ff /repeat -interval 500 $1 /window scroll +1
	
#### /on, /off, /toggle an option (boolean)

	/alias add /on /set $1 on
	/alias add /off /set $1 off
	/alias add /toggle /set $1 toggle

#### Append to a setting

	/alias add append /eval /set $1 ${$1}$2-

#### Add current channel to autojoin

	/alias add addautojoin  /eval /set irc.server.$server.autojoin ${irc.server.$server.autojoin},$channel

#### Test a pending script

	/alias add /runpendingscript /exec -norc wget -P /tmp/ 'http://weechat.org/files/scripts/pending/$1' ; /wait 1 /script load /tmp/$1


## Keybindings
	
#### Modify a key binding

	/key bind meta-+ /input insert /bind\x20; /input grab_key_command

#### Scroll an hour up/down (alt-shift-p/n)

	/key bind meta-P /window scroll -1h
	/key bind meta-N /window scroll +1h


## Filter

#### Filter nick changes in which only letter case changes

	/filter add changesamenick * irc_nick ^(\S+) is now known as \1$

#### filter join/left/quit/nick messages in backlog (for english only!)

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

#### backup weechat configs

       tar --exclude ~/.weechat/logs -acvf ~/weechat-backup-$(date +%y-%m-%d).tar.gz ~/.weechat
