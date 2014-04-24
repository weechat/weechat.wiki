### Change messages displayed

Display URLs in green:

    /trigger add url_color modifier weechat_print "${tg_notify}" "==\S+://\S+==${color:green}$0${color:reset}=="

Modify messages starting with '>' to display green text:

    /trigger add greentext modifier weechat_print "${tg_notify} && ${tg_message_nocolor} =~ ^>" "/(.*)/${tg_prefix}\t${color:green}${tg_message}"

Darken join messages (with color 237):

    /trigger add irc_join modifier 2000|weechat_print "${tg_tags} =~ ,irc_join," "/.*/${tg_prefix}\t${color:237}${tg_message_nocolor}"

Customize JOIN message:

    /trigger add irc_join modifier 2000|weechat_print "${tg_tags} =~ ,irc_join," "/.*[^(](\(.*\)).*/${color:237}${tg_tag_nick} with host $1 joined ${channel}/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"

Customize PART message:

    /trigger add irc_part modifier 2000|weechat_print "${tg_tags} =~ ,irc_part," "/.*[^(](\(.*\)).*\ (\(.*\))/${color:237}${tg_tag_nick} with host $1 part ${channel} with message $2/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"

Customize QUIT message:

    /trigger add irc_quit modifier 2000|weechat_print "${tg_tags} =~ ,irc_quit," "/.*[^(](\(.*\)).*\ (\(.*\))/${color:237}${tg_tag_nick} with host $1 quit ${channel} with message $2/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"

Customize NICK message:

    /trigger add irc_nick modifier 2000|weechat_print "${tg_tags} =~ ,irc_nick," "/.*irc_nick1_([^,]*),irc_nick2_([^,]*).*/You are now known as $2, formerly known as $1/tg_tags /.*/${tg_prefix}\t${tg_tags}"

Colors for join/part/quit (append to trigger.conf):
![join/part/quit colors](http://weechat.arza.us/joinpartquit-colors.png)

    join.arguments = "2000|weechat_print"
    join.command = ""
    join.conditions = "${tg_tags} =~ irc_join"
    join.enabled = on
    join.hook = modifier
    join.regex = ";\(\x1927([a-zA-Z0-9~@:./_-]+)[^a-z]+\);${color:28}(${color:22}$1${color:28}); ;(#\S+);${color:0}$1;"
    join.return_code = ok
    part.arguments = "2000|weechat_print"
    part.command = ""
    part.conditions = "${tg_tags} =~ irc_part"
    part.enabled = on
    part.hook = modifier
    part.regex = ";\(\x1927([a-zA-Z0-9~@:./_-]+)[^a-z]+\);${color:124}(${color:88}$1${color:124}); ;\(\x19...([^@]+)\x19..\);${color:124}(${color:88}$1${color:124}); ;(#\S+);${color:233}$1;"
    part.return_code = ok
    quit.arguments = "2000|weechat_print"
    quit.command = ""
    quit.conditions = "${tg_tags} =~ irc_quit"
    quit.enabled = on
    quit.hook = modifier
    quit.regex = ";\(\x1927([a-zA-Z0-9~@:./_-]+)[^a-z]+\);${color:88}(${color:52}$1${color:88}); ;\(\x19...([^@]+)\x19..\);${color:88}(${color:52}$1${color:88});"
    quit.return_code = ok



### Notify

Execute a command when "FlashCode" joins Channel #weechat on freenode:

    /trigger add jnotify signal *,irc_in_join "${server}.${channel}.${nick} =~ freenode.#weechat.FlashCode" "" "/shell beep -f 400"

### Relay

Clear away on relay connect:

    /trigger add relay_awayclear signal relay_client_connected "" "" "/away -all"

Set away on relay disconnect:

    /trigger add relay_setaway signal relay_client_disconnected "" "" "/away -all I am away"

### Other triggers

Block query from nick "FlashCode". Channel has to be the name of message receiver (own nick!). In example the own nick is "nils_2":

    /trigger add block_query_FlashCode modifier "irc_in_privmsg" "${tg_modifier_data} == freenode && ${nick} == FlashCode && ${channel} == nils_2" "/.*//" ""

Auto-respond with "pong" to "ping" queries:

    /trigger add pong print "" "${type} == private && ${tg_message} == ping" "" "pong"