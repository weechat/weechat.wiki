**IMPORTANT**: all these settings require WeeChat >= 1.8.

#### a very beautiful, but complex buflist (provided as command and in a more readable form)
Courtesy of `squigz` on IRC
##### Notes: #####

-Mouse interaction with the buflist does not work, due to the separators

-The separator (───────) is currently 20 characters wide, which means your buflist bar has to be this wide. Variable width will be added later

-The WeeChat setup pictured also uses the `buflist.look.sort` setting to sort disconnected servers after others. This, however, can result in non-intuitive buffer movement, due to this not actually changing the buffer number. 

![squigz buflist](http://i.imgur.com/wSBlEQu.png)

```
/set buflist.look.sort irc_server.disconnected,number

/set buflist.format.buffer ${if:${type}==server?${if:${window[gui_current_window].buffer.local_variables.server}==${buffer.local_variables.server}?${color:lightblue}────────────────────${\n}${color:lightblue}${if:${irc_server.is_connected}?${color:green}:${color:lightred}}• ${color:lightblue}${name}${format_hotlist}:${color:237}────────────────────${\n}${color:237}${if:${irc_server.is_connected}?${color:green}:${color:lightred}}• ${color:237}${name}}${format_lag}${format_hotlist}:}${if:${type}=~(channel|private)?${color:237}${indent}${color_hotlist}${name}${format_hotlist}:}${if:${type}!~(channel|private|server)?${color:237}  ${name}:}

/set buflist.format.buffer_current ${if:${type}==server?${if:${window[gui_current_window].buffer.local_variables.server}==${buffer.local_variables.server}}?${color:lightred}────────────────────${\n}${color:lightred}${if:${irc_server.is_connected}?${color:green}:${color:lightred}}• ${name}${format_hotlist}:${color:237}────────────────────${\n}${color:237}${if:${irc_server.is_connected}?${color:green}:${color:lightred}}• ${name}}${format_lag}${format_hotlist}:${if:${type}=~(channel|private)?${color:lightblue}│ ${name}:${if:${type}!~(channel|private|server)?${color:lightblue} ${name}:}}}
```


```
buflist.format.buffer
${if:${type}==server?
        ${if:${window[gui_current_window].buffer.local_variables.server}==${buffer.local_variables.server}?
                ${color:lightblue}────────────────────${\n}${color:lightblue}
                ${if:${irc_server.is_connected}?
                        ${color:green}
                :${color:lightred}
                }
                • ${color:lightblue}${name}${format_hotlist}
        :${color:237}────────────────────${\n}${color:237}
                ${if:${irc_server.is_connected}?
                        ${color:green}
                :${color:lightred}
                }
                • ${color:237}${name}
        }
        ${format_lag}${format_hotlist}
:}
${if:${type}=~(channel|private)?
        ${color:237}${indent}${color_hotlist}${name}${format_hotlist}
:}
${if:${type}!~(channel|private|server)?
                ${color:237}  ${name}
:}



buflist.format.buffer_current
${if:${type}==server?
        ${if:${window[gui_current_window].buffer.local_variables.server}==${buffer.local_variables.server}}?
                ${color:lightred}────────────────────${\n}${color:lightred}
                ${if:${irc_server.is_connected}?
                        ${color:green}
                :${color:lightred}
                }
                • ${name}${format_hotlist}
        :${color:237}────────────────────${\n}${color:237}
                ${if:${irc_server.is_connected}?
                        ${color:green}
                        :${color:lightred}
                }
                • ${name}
        }
        ${format_lag}${format_hotlist}
:${if:${type}=~(channel|private)?
        ${color:lightblue}│  ${name}
        :${if:${type}!~(channel|private|server)?
                ${color:lightblue}  ${name}
        :}
}}
```


#### display server buffers with different forground and background color, also some buffers have its own background color (##android-de*, #weechat*, #debian*)
Courtesy of `jokrebel` on IRC

![jokrebel buflist](http://storage6.static.itmages.com/i/17/0519/h_1495224079_6732505_62ae2a3f61.jpeg)

```
/set buflist.format.indent "├"
/set buflist.format.buffer_current "${color:,88}${cut:20,,${format_buffer}<<<<<<<<<<<<<<<<<}"
/set buflist.format.buffer "${format_number}${indent}${format_nick_prefix}${if:${buffer.type}==1||${type}==0?${color:23}:${color_hotlist}${if:${type}==private?${color:104,238}:${color_hotlist}${if:${type}==server?${color:10,89}:${color_hotlist}}${if:${buffer.name}=*freenode.#weechat*||${buffer.name}=*freenode.##android-de*||${buffer.name}=*freenode.#debian*?${color:,16}:${color:hotlist}}}}${cutscr:+15,+,${name}}${format_hotlist}"
```


#### darken server and non-channel buffer (eg /script, /color buffer) , size of buffername is 12 chars:
![nils_2 buflist](http://i.imgur.com/mmogE5c.png)
```
/set buflist.format.buffer "${format_number}${indent}${format_nick_prefix}${if:${buffer.type}==1||${type}==0||${type}==server?${color:238}:${color_hotlist}}${cutscr:+12,+,${name}}${format_hotlist}
```
