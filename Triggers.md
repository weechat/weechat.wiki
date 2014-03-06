#### Some trigger examples

Display URLs in green:

    /trigger add url_color modifier weechat_print "${tg_notify}" "==\S+://\S+==${color:green}$0${color:reset}=="


Execute a command when "FlashCode" joins Channel #weechat on freenode:

    /trigger add jnotify signal *,irc_in_join "${server}.${channel}.${nick} =~ freenode.#weechat.FlashCode" "" "/shell beep -f 400"


Modify messages starting with '>' to display green text:

    /trigger add greentext modifier "weechat_print" "{tg_tags} =~ ,irc_privmsg," "/^>(.*)/{color:green}/tg_message_nocolor /.*/{tg_prefix}\t{tg_message_nocolor}" ""


darken join messages (with color 237):

    /trigger add irc_join modifier 2000|weechat_print "${tg_tags} =~ ,irc_join," "/.*/${tg_prefix}\t${color:237}${tg_message_nocolor}"


customise JOIN message:

    /trigger add irc_join modifier 2000|weechat_print "${tg_tags} =~ ,irc_join," "/.*[^(](\(.*\)).*/${color:237}${tg_tag_nick} with host $1 joined ${channel}/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"


customise PART message:

    /trigger add irc_part modifier 2000|weechat_print "${tg_tags} =~ ,irc_part," "/.*[^(](\(.*\)).*\ (\(.*\))/${color:237}${tg_tag_nick} with host $1 part ${channel} with message $2/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"


customise QUIT message:

    /trigger add irc_quit modifier 2000|weechat_print "${tg_tags} =~ ,irc_quit," "/.*[^(](\(.*\)).*\ (\(.*\))/${color:237}${tg_tag_nick} with host $1 quit ${channel} with message $2/tg_message_nocolor /.*/${tg_prefix}\t${tg_message_nocolor}"


customise NICK message:

    /trigger add irc_nick modifier 2000|weechat_print "${tg_tags} =~ ,irc_nick," "/.*irc_nick1_([^,]*),irc_nick2_([^,]*).*/You are now known as $2, formerly known as $1/tg_tags /.*/${tg_prefix}\t${tg_tags}"


block query from nick "FlashCode". Channel has to be the name of message receiver (own nick!). In example the own nick is "nils_2":

    /trigger add block_query_FlashCode modifier "irc_in_privmsg" "${tg_modifier_data} == freenode && ${nick} == FlashCode && ${channel} == nils_2" "/.*//" ""

### Set and unset away on relay client connect/disconnect

Clear away on relay connect

    /trigger add relay_awayclear signal relay_client_connected "" "" "/away -all"
Set away on relay disconnect

    /trigger add relay_setaway signal relay_client_disconnected "" "" "/away -all I am away"