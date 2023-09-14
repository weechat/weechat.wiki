**You can make some useful aliases with perlexec.pl.**

#### Install perlexec.pl:

```
/script install perlexec.pl
```

#### Toggle between two values in a setting:
(This alias is obsolete with WeeChat ≥ 3.4, use /toggle command).

```
/alias add togglestr /mute /perlexec my ($o,$a,$b)=split /!/, '$*'\; weechat::command "", weechat::config_string(weechat::config_get $o) eq $a ? "/set $o $b" : "/set $o $a"
/alias add toggleint /mute /perlexec my ($o,$a,$b)=split /!/, '$*'\; weechat::command "", weechat::config_integer(weechat::config_get $o) eq $a ? "/set $o $b" : "/set $o $a"
```

Usage:

```
/key bind <key> /togglestr setting!value1!value2
```

#### Toggle multi-row bars:

```
/toggleint weechat.bar.title.size!1!0
/toggleint weechat.bar.input.size_max!1!0
```

#### Toggle multi-column bars:

```
/togglestr weechat.bar.buffers.filling_left_right!vertical!columns_vertical
```

#### Toggle date in timestamps:

```
/alias add toggletime /togglestr weechat.look.buffer_time_format!${color:240}%H${color:239}%M${color:236}%S!${color:238}%d${color:237}%m${color:240}%H${color:239}%M${color:236}%S
```

#### Toggle truncating long nicks when they are aligned:

```
/alias add togglelongnicks /toggleint weechat.look.prefix_align_max!12!0
```

#### Toggle nick alignment:

```
/alias add togglealign /togglestr weechat.look.prefix_align!right!none
```

#### Toggle away status:

```
/alias add toggleaway /perlexec weechat::command('', weechat::buffer_get_string($buffer,'localvar_away') ? '/away -all' : '/away -all $*');
/key bind meta-A /toggleaway afk for a few hours
```

#### Toggle hiding buffer:

```
/alias add togglehidden /perlexec weechat::command($buffer, weechat::buffer_get_integer($buffer, "hidden") ? "/buffer unhide" : "/buffer hide");
```
	
#### Close current buffer if it isn't a server buffer:

```
/alias add closeifnotserver /perlexec if(weechat::buffer_get_string($buffer, "localvar_type") ne "server"){ weechat::command($buffer, "/buffer close")\; }
```

#### Temporarily disable one filter in current buffer (modify the filter arguments):

```
/alias add togglesmart /perlexec if(!defined $f){my $f\;} if($f==1){$f=0\;weechat::command('',"/filter del smart\n/filter add smart * irc_smart_filter *")\;}else{$f=1\;weechat::command('', "/filter del smart\n/filter add smart *,!irc.".weechat::buffer_get_string($buffer,'name').' irc_smart_filter *')\;}
```

#### Kick someone with a random kick message (using command 'fortune'):

```
/alias add kickf /perlexec weechat::command($buffer, "/kick $1 ".`fortune -s|tr "\t\n" "  "`)\;
```

#### Switch to a random nick:

```
/alias add rnick /perlexec weechat::command('',"/nick a" . join'', map +(0..9,'a'..'z','A'..'Z')[rand(10+26*2)], 1..8)
```

#### Create /## aliases to switch to buffers:

```
/perlexec weechat::command '', "/alias add $_ /buffer $_" for (1..99)
```

#### Run a command for each nick in channel:

```
/alias add foreachuser /perlexec my $b=$buffer\; my $i=weechat::infolist_get("irc_nick", "", weechat::buffer_get_string($b, "localvar_server").",".weechat::buffer_get_string($b, "localvar_channel"))\; while(weechat::infolist_next($i)){ weechat::command($b, "$* ".weechat::infolist_string($i, "name"))\; } weechat::infolist_free($i)\;
```

#### Append nicklist to a command:

```
/alias add foreachuser2 /perlexec my $b=$buffer\; my $i=weechat::infolist_get("irc_nick", "", weechat::buffer_get_string($b, "localvar_server").",".weechat::buffer_get_string($b, "localvar_channel"))\; my $s\; while(weechat::infolist_next($i)){ $s.=weechat::infolist_string($i, "name")." "\; } weechat::command($b, "$* $s")\; weechat::infolist_free($i)\;
```

#### Run a command for nicks in groups of three:

```
/alias add foreachuser3 /perlexec my $b=$buffer\; my $i=weechat::infolist_get("irc_nick", "", weechat::buffer_get_string($b, "localvar_server").",".weechat::buffer_get_string($b, "localvar_channel"))\; my $s=""\; my $a=0\; while(weechat::infolist_next($i)){ $s.=weechat::infolist_string($i, "name")." "\; $a++\; if($a==3){weechat::command($b, "$* $s")\;$s=""\;$a=0\;} } weechat::command($b, "$* $s")\; weechat::infolist_free($i)\;
```

Usage:

```
/foreachuser /command
```

Note: the second slash is important, otherwise a message is sent.

#### Append the host of a nick to a command:

```
/alias add gethost /perlexec my $i=weechat::infolist_get 'irc_nick', '', weechat::buffer_get_string($buffer, 'localvar_server').','.weechat::buffer_get_string($buffer, 'localvar_channel').',$1'\; weechat::command '', '$2- '.weechat::infolist_string($i, 'host') if weechat::infolist_next $i\; weechat::infolist_free $i \;
/gethost nick /print
```

#### Rejoin inactive channels:

```
/alias add joininactive /allchan /perlexec if(weechat::buffer_get_integer($buffer, 'nicklist_nicks_count')==0){ weechat::command($buffer, "/join")\; }
```

---

Arguments for the aliases are included in perl code so don't use them with unknown input.

Inspired by http://wouter.coekaerts.be/irssi/aliases.