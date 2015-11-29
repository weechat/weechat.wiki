## Tips, aliases, keybindings, ideas...
	
##### Set yourself away and detach

	/alias add /detach /away -all away; /exec -bg tmux detach
	
##### Fast-forward your buffer

	/alias add /ff /repeat -interval 500 $1 /window scroll +1
	
##### /on, /off, /toggle

	/alias add /on /set $1 on
	/alias add /off /set $1 off
	/alias add /toggle set $1 toggle
	
##### Modify a key binding

	/key bind meta-+ /input insert /bind\x20; /input grab_key_command
	
##### Go to cursor mode on the last chat line

	/cursor go status ; /cursor move up ; /cursor move area_right ; /cursor move up ; /cursor move up
	
##### Swap two non-active windows

	/window swap -window 2 right
	
##### Scroll an hour up/down

	/key bind meta-P /window scroll -1h
	/key bind meta-N /window scroll +1h

(alt-shift-p/n)

##### Test a pending script

	/alias add /runpendingscript /exec -norc wget -P /tmp/ 'http://weechat.org/files/scripts/pending/$1' ; /wait 1 /script load /tmp/$1

##### Enable hotlist changes for buffers displayed in inactive windows

	/script install perlexec.pl	
	/set weechat.look.hotlist_add_conditions "${away} || ${buffer} != ${window.buffer}"
	/trigger addreplace windowswitch signal window_switch "" "" "/perlexec weechat::buffer_set(weechat::window_get_pointer('${tg_signal_data}','buffer'), 'hotlist', -1);"

##### Append to a setting

	/alias add append /eval /set $1 ${$1}$2-

