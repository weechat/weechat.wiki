## Triggers (for WeeChat >= 1.1)

### Change messages displayed

Display URLs in color 32 (blue):

	/trigger add url_color modifier "weechat_print" "${tg_tags} !~ irc_quit" ";[a-z]+://\S+;${color:32}${re:0}${color:reset};" ""


Modify messages starting with '>' to display green text:

	/trigger add greentext modifier "weechat_print" "${tg_message_nocolor} =~ ^>[^:._]" "/(.*)/${tg_prefix}\t${color:34}${tg_message}" ""

Darker join messages (with color 237):

    /trigger add irc_join modifier 2000|weechat_print "${tg_tags} =~ ,irc_join," "/.*/${tg_prefix}\t${color:237}${tg_message_nocolor}"

Customize JOIN message:

    /trigger add irc_join modifier 2000|weechat_print "${tg_tags} =~ ,irc_join," "/.*[^(]\((.*)\).*/${color:237}${tg_tag_nick} with host ${re:1} joined ${channel}/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"

Customize PART message:

    /trigger add irc_part modifier 2000|weechat_print "${tg_tags} =~ ,irc_part," "/.*[^(]\((.*)\).*\ (.*)/${color:237}${tg_tag_nick} with host ${re:1} part ${channel} with message ${re:2}/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"

Customize QUIT message:

    /trigger add irc_quit modifier 2000|weechat_print "${tg_tags} =~ ,irc_quit," "/.*[^(]\((.*)\).*\ (\(.*\))/${color:237}${tg_tag_nick} with host ${re:1} quit ${channel} with message ${re:2}/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"

Customize NICK message:

    /trigger add irc_nick modifier 2000|weechat_print "${tg_tags} =~ ,irc_nick," "/.*irc_nick1_([^,]*),irc_nick2_([^,]*).*/You are now known as ${re:2}, formerly known as ${re:1}/tg_tags /.*/${tg_prefix}\t${tg_tags}"

Colors for join/part/quit/nick/mode/disconnect:
![join/part/quit colors](http://weechat.arza.us/joinpartquit-colors.png)

    /trigger add join modifier "weechat_print" "${tg_tags} =~ irc_join|irc_nick_back" ";\(\x1927([a-zA-Z0-9^~@:./_-]+)[^a-z]+\);${color:28}(${color:22}${re:1}${color:28}); ;([#&!]\S+);${color:0}${re:1};" ""
    /trigger add part modifier "weechat_print" "${tg_tags} =~ irc_part" ";\(\x1927([a-zA-Z0-9^~@:./_-]+)[^a-z]+\);${color:124}(${color:88}${re:1}${color:124}); ;\(\x19...([^@]+)\x19..\);${color:124}(${color:88}${re:1}${color:124}); ;([#&]\S+);${color:238}${re:1}; ;([#&]\S+$);${color:0}${re:1};" ""
    /trigger add quit modifier "weechat_print" "${tg_tags} =~ irc_quit" ";\(\x1927([a-zA-Z0-9^~@:./_-]+)[^a-z]+\);${color:88}(${color:52}${re:1}${color:88}); ;\(\x19...([^@]+)\x19..\);${color:88}(${color:52}${re:1}${color:88});" ""
    /trigger add mode modifier "weechat_print" "${tg_tags} =~ irc_mode" ";Mode;${color:240}Mode; ; by ; ${color:240}by ; ;(\+\S+);${color:29}${re:1}; ;\[\W+(-\S+);[${color:137}${re:1};" ""
    /trigger add nick modifier "weechat_print" "${tg_tags} =~ irc_nick" ";is now known as;${color:242}is now known as;" ""
    /trigger add disconnect modifier "weechat_print" "${tg_tags} !~ . && ${tg_buffer} !~ irc.server." "; irc: disconnected from server;\t$${color:240}irc: disconnected from server$;" ""

Respond a given text embedded in "((my text))"

    /trigger add respond print "" "${tg_message_nocolor} =~ \(\((.*)\)\)" "/.*\(\((.*)\)\).*/${re:1}/" "your text: ${tg_message}" "ok"

##### Append label to message from certain users

```
/trigger add userlabel modifier "weechat_print" "" "/^[^@]+@(.+)$/${re:1}/tg_tag_host /^.+$/${re:0} ${color:darkgray}${plugins.var.trigger.userlabel.${tg_tag_host}}" ""
```

This trigger uses hostname of user from variable `${tg_tag_host}` to determine what label should be appended. Since the variable contains both username and host, we strip it off using the first regex. The second regex is for appending the label that is stored in option `plugins.var.trigger.userlabel.*`.

For test, set label `[idiot]` for user with host `unaffiliated/tomoe-mami/x-1769741`:

```
/set plugins.var.trigger.userlabel.unaffiliated/tomoe-mami/x-1769741 [idiot]
```

### Block all IRC CTCP messages except ACTION (`/me`)

    /trigger add block_ctcp modifier "irc_in_privmsg" "${arguments} =~ ^[^ ]+ :${\x01}.*${\x01}$ && ${arguments} !~ ^[^ ]+ :${\x01}ACTION" "/.*//"

### Input

Remove spaces at the end of messages/commands sent:

    /trigger add spaces_out modifier "input_text_for_buffer" "" "/ +$//"

Different color for commands:

    /trigger add input_command_color modifier "input_text_display" "${tg_string} =~ ^/($|[^/])" "#/(.+)#${color:39}/${color:74}${re:1}#"

Preview colors of `weechat.color.chat_nick_colors` in input bar ([demo](http://gfycat.com/EquatorialDenseGoldenretriever)):

```
/trigger add preview_nick_colors modifier 2000|input_text_display
/trigger set preview_nick_colors conditions ${tg_string} =~ ^/set\s+weechat\.color\.chat_nick_colors\s+
/trigger set preview_nick_colors regex /^\S+\s+\S+(.+)$/${re:1}/tg_string_nocolor /([^",]+)/${color:${re:1}}${re:1}${color:default}/tg_string_nocolor /^(\S+\s+\S+).*$/${re:1}${tg_string_nocolor}/tg_string
```


### Notify

Execute a command when "FlashCode" joins Channel #weechat on freenode:

    /trigger add jnotify signal *,irc_in_join "${server}.${channel}.${nick} =~ freenode.#weechat.FlashCode" "" "/shell beep -f 400"

Show a libnotify desktop notification via `notify-send`:

*More complicated than it needs to be because it HTML escapes "&", "<" and ">" because of [libnotify oddities](https://wiki.ubuntu.com/NotificationDevelopmentGuidelines#If_a_notification_uses_a_.2BIBw.3C.2BIB0_or_.2BIBw.26.2BIB0_character.2C_and_it_has_missing_or_wrong_text) and uses `tg_message` as a temporary variable.*

    /trigger add osd print '' '${tg_highlight}' '/.*/${weechat.look.nick_prefix}${tg_prefix_nocolor}${weechat.look.nick_suffix} ${tg_message_nocolor}/ /["\\]/${esc:\\}${re:0}/ /[\\]{2}/${re:0}${re:0}/ /&/&amp;/ /</&lt;/ />/&gt;/' '/exec -norc -nosw notify-send -i weechat "${buffer.full_name}" "${tg_message}"'

### Relay

Clear away on relay connect:

    /trigger add relay_awayclear signal relay_client_connected "" "" "/away -all"

Set away on relay disconnect:

    /trigger add relay_setaway signal relay_client_disconnected "" "" "/away -all I am away"

Set away when last relay client disconnects:

    /trigger add relay_setaway signal relay_client_disconnected "${info:relay_client_count,connected} == 0" "" "/away -all I am away"

### Relaybot
\<botnick\> \<foo\> message  -->  \<foo\> message
IRC message level change:

	/trigger add relaybot modifier "irc_in2_privmsg" "${nick} == botnick" "/^(:)(botnick)(!\S+@\S+ )(PRIVMSG #channel :)<(\S+)> (.*)/${re:1}${re:5}${re:3}${re:4}${re:6}/" ""

weechat_print level change:

	/trigger add relaybot2 modifier weechat_print "${tg_tag_host} == ~bot@botmask" "/.*<([^>]+)> (.*)/${re:1}\t${re:2}/"

### Other triggers

Block query from nick "FlashCode". Channel has to be the name of message receiver (own nick!):

    /trigger add block_query_FlashCode modifier "irc_in_privmsg" "${tg_modifier_data} == freenode && ${nick} == FlashCode && ${channel} == ${info:irc_nick,${server}}" "/.*//" ""

Auto-respond with "pong" to "ping" queries:

    /trigger add pong print "" "${type} == private && ${tg_message} == ping" "" "pong"

Auto-respond with "nick: bar" to someone saying ".foo":

    /trigger add foobar print "" "${tg_notify} && ${tg_tag_nick} && ${tg_message_nocolor} == .foo" "" "${tg_tag_nick}: bar"

Replace outgoing IRC messages, in same fashion as script text_replace.py:

    /trigger add replacebox modifier irc_out1_PRIVMSG "" "/\[x\]/☑/ /\[ \]/☐"

### Automode (in Alias) & Temporary Topic Lock Examples

Create an Alias called aop that allows you to op (or any other mode +o, +v) a user based on their host on channel join (useful for networks without services) -- You have to use /aop on the buffer you want the auto op on, also this now works on networks other than freenode but you will need at least WeeChat 1.0-dev (git: v0.4.3-566-gfe872f2) [May 28th] as there was a bug originally:

    /alias add aop /trigger addreplace opme$2 signal *,irc_in_join "${server}.${channel}.${host} =~ $server.$channel.$1" "" "/quote -server $server mode $channel +o ${nick}"

    /aop *!*@example.org name

Sometimes you want people to be able to change the topic in your channel but you'd like to enforce a delay before the topic can be set again, thus when topic changes set +t, wait, set -t -- Example for channel ##vp on server named "freenode" (look at /help wait to adjust the delay):

    /trigger addreplace topiclock signal *,irc_in_topic "${server}.${channel} =~ freenode.##vp" "" "/quote -server freenode mode ##vp +t;/wait 2m /quote -server freenode mode ##vp -t"

The above can be made generic using /alias like in the first example. irc_in_* is a signal name, this can be very useful, as you can see irc_in_join and irc_in_topic were used, but there are many more, just look at the tags.

### Send WHOIS when a query buffer is opened

This trigger requires Weechat 1.3

```
/trigger add whois_on_query signal irc_pv_opened
/trigger set whois_on_query command /command -buffer ${buffer[${tg_signal_data}].full_name} * wii ${buffer[${tg_signal_data}].local_variables.channel}
```

Few notes:

1. In a signal trigger, `${buffer}` always points to current buffer not the buffer where the signal occurred. 
2. Because of point 1, we have to use `/command -buffer` to prevent Weechat from executing the command in the 
   wrong buffer.
3. To get the buffer where the signal occurred and all its properties we have to use the hdata syntax: 
   `${buffer[<pointer>].<property>}`. In `irc_pv_opened` signal, the variable `${tg_signal_data}` contains
   the newly created buffer pointer so we use that.
4. `irc_pv_opened` signal doesn't have variable for the target/recipient nickname of a query buffer. There is 
   `${nick}` but it's for your own nickname. The only way to get the target nickname is by accessing buffer's 
   local variable `channel` (not to be confused with IRC channel). That's why we use
   `${buffer[${tg_signal_data}].local_variables.channel}` for `/wii` parameter.

### Toggle time display on buffer

This is an attempt at porting [toggle_time.py][] to trigger:

```
/trigger add cmd_toggle_time command toggle_time
/trigger set cmd_toggle_time regex /.*/${weechat.look.buffer_time_format}\n/tg_argv0 /^[^\n]+\n$//tg_argv0 /^\n$/${tg_argv1}/tg_argv0
/trigger set cmd_toggle_time command /mute /set weechat.look.buffer_time_format "${tg_argv0}"
```
The `\n` in the regex part is needed because WeeChat's regex can not replace empty string (`/^$/${tg_argv1}/tg_argv0` doesn't work).

After creating this trigger you can run `/toggle_time` followed by format of time. For example: `/toggle_time %H:%M:%S`

[toggle_time.py]: https://www.weechat.org/files/temp/scripts/toggle_time.py

### Tab-complete last nickname who sent message in a channel

Similar to script [zerotab.py][], this will complete the last nickname who sent message in a channel if you press Tab while Weechat's input is empty. It needs two triggers. The first one is for watching incoming message and putting the nickname who sent that message into buffer's localvar `last_nick`:

```
/trigger add last_nick print irc.*;notify_message
/trigger set last_nick conditions ${tg_displayed} && ${type} == channel && ${tg_tag_nick} != ${nick}
/trigger set last_nick command /buffer set localvar_set_last_nick ${tg_tag_nick}
```

The second one is for inserting the value of localvar `last_nick` to input bar:

```
/trigger add complete_last_nick command_run "/input complete_next"
/trigger set complete_last_nick conditions ${type} == channel && ${buffer.input_buffer_length} == 0 && ${last_nick}
/trigger set complete_last_nick command /input insert ${last_nick}
```

[zerotab.py]: https://github.com/weechat/scripts/blob/master/python/zerotab.py

### Auto-away

We can use trigger to automatically set away status after certain amount of inactivity. A `timer` trigger will be used for checking `${info:inactivity}` (variable that contains the amount of seconds with no key/mouse activity) and setting the away status. For removing the away status, we'll use a `signal key_pressed` trigger. There is one problem with `signal key_pressed`. Weechat treats special keys like arrow up/F1/Home/etc as multiple "keys" (for example, arrow up is `^[`, `[`, and `A`) and will call the trigger multiple times. This means we can not simply use `/away` inside this trigger to remove the away status because it will send IRC command `AWAY` to server multiple times. We're going to need a custom away command:

```
/trigger add cmd_custom_away command custom_away
/trigger set cmd_custom_away conditions (${tg_argv_eol1} && ${plugins.var.trigger.away_flag} != on) || (${tg_argv_eol1} == && ${plugins.var.trigger.away_flag} == on)
/trigger set cmd_custom_away regex /.+/${tg_argv1}\n/tg_argv0 /^.+\n$/on/tg_argv0 /^\n$/off/tg_argv0
/trigger set cmd_custom_away command /mute /away -all ${tg_argv_eol1};/mute /set plugins.var.trigger.away_flag ${tg_argv0}
```

That `${tg_argv_eol1} == ` in the `condition` isn't a typo. That's how to check if a variable is not set inside trigger.

If you're using Weechat >= 1.2 you can replace `plugins.var.trigger.away_flag` with environment variable  (so you won't clutter `plugins.conf`). For example:

```
/trigger set cmd_custom_away conditions (${tg_argv_eol1} && ${env:weechat_away} != on) || (${tg_argv_eol1} == && ${env:weechat_away} == on)
/trigger set cmd_custom_away command /mute /away -all ${tg_argv_eol1};/mute /set env weechat_away ${tg_argv0}
```

You can test the new command by running:

```
/custom_away foo
/custom_away bar
/custom_away
/custom_away
```

If the trigger is correctly set, only the first and the third command will have any effect.

Now we create the timer trigger and set its interval to 5 minutes (300000 ms):

```
/trigger addoff autoaway_idle_timer timer 300000;0;0
/trigger set autoaway_idle_timer conditions ${info:inactivity} >= 300
/trigger set autoaway_idle_timer command /custom_away Auto-away after 5 min. of no activity;/mute /trigger enable autoaway_idle_key;/wait 1s /mute /trigger disable autoaway_idle_timer
```

The `/wait 1s` is needed because Weechat prevent a trigger from disabling itself while it's still running.

Next is the key pressed trigger:

```
/trigger addoff autoaway_idle_key signal key_pressed
/trigger set autoaway_idle_key command /custom_away;/mute /trigger enable autoaway_idle_timer;/wait 1s /mute /trigger disable autoaway_idle_key
```

Finally to test it just run `/trigger enable autoaway_idle_timer` and idle for 5 minutes.

### Silence users with no +x umode (QuakeNet and UnderNet)

```
/trigger add quakenet_undernet_pm signal quakenet,irc_in_privmsg;undernet,irc_in_privmsg "${host} !~ (users.quakenet.org|users.undernet.org|znc@znc.in) && ${channel} == ${info:irc_nick,${server}}" "" "/msg -server ${server} ${nick} Please set the umode +x to chat with me.;/quote -server ${server} silence +${host}" "ok"
```

### Colors messages based on gender

Shows messages in pink when a woman is talking and blue if he's a man. You need to enable the mouse. Then press the middle-click button on a nickname in the nicklist and press 'f' if she's a woman or 'm' for a man.

```
/key bindctxt cursor @item(buffer_nicklist):f /window ${_window_number};/trigger add female_${nick} modifier weechat_print "\${tg_tags} =~ ,irc_privmsg, && \${tg_tag_nick} == ${nick}" "/(.*)/\${tg_prefix}\t\${color:magenta}\${tg_message}/";/cursor stop
/key bindctxt cursor @item(buffer_nicklist):m /window ${_window_number};/trigger add male_${nick} modifier weechat_print "\${tg_tags} =~ ,irc_privmsg, && \${tg_tag_nick} == ${nick}" "/(.*)/\${tg_prefix}\t\${color:lightblue}\${tg_message}/";/cursor stop
```

### Upgrade scripts at midnight

```
/trigger add upgrade_scripts signal day_changed "" "" "/script update;/wait 10s /script upgrade" "ok"
```

### Kickban with mouse
Auto kick ban a user with his host when you press 'B' on a nick in cursor mode (you need the perlexec.pl script).

There is a little problem: we /who the user in case his host do not figure in the infolist. But the /who will be useful only if the last channel the user joined is the channel we want to kickban him ([https://github.com/weechat/weechat/issues/470](https://github.com/weechat/weechat/issues/470)) Otherwise you could remove /who ${nick} and put /who ${channel}. If you do that you may want to change /wait 2s to /wait 5s

```
/key bindctxt cursor @item(buffer_nicklist):B /window ${_window_number};/who ${nick};/wait 2s /perlexec my $infolist=weechat::infolist_get("irc_nick", "", '${server},${channel},${nick}')\;weechat::infolist_next($infolist)\;my $hostname = (split("@", weechat::infolist_string($infolist, "host")))[1]\;weechat::command("", '/trigger addreplace auto_kb_${server}_${channel}_${nick}_${date:%Y_%m_%d_%H_%M_%S} signal ${server},irc_in_join "\\${channel} =~ ${channel} && \\${host} =~ ' . $hostname . '" "" "/quote -server ${server} MODE ${channel} +b *!*@' . $hostname . '\;/command -buffer irc.${server}.${channel} irc /kick ${channel} ${nick} bye bye" "ok"')\;weechat::command("", '/kickban ${channel} ${nick} bye bye')\;weechat::infolist_free($infolist);/cursor stop
```

### Stuck?

Don't forget about /trigger monitor trigger_name and /debug tags (set again to disable)

Return to Documentation here: http://weechat.org/files/doc/devel/weechat_user.en.html#trigger_plugin