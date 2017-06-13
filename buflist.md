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


#### darken server and non-channel buffer (eg /script, /color buffer) , size of buffer name is limited to 12 chars and buffers without action will be hidden, to shorten the list (does not effect freenode.#weechat*):
![nils_2 buflist](http://i.imgur.com/8hUIQgA.png)
```
/set buflist.format.buffer "${format_number}${indent}${format_nick_prefix}${if:${buffer.type}==1||${type}==0||${type}==server?${color:238}:${color_hotlist}}${cutscr:+15,+,${name}}${format_hotlist}"
/set buflist.format.buffer_current "${color:,red}${hide:>,${buffer[last_gui_buffer].number}}${indent}${format_nick_prefix}${color_hotlist}${cutscr:+15,+,${name}}"
/set buflist.look.display_conditions "${buffer.type}==1||${type}==server&&${buffer.active}>0||${type}==private||${buffer.name}=*freenode.#weechat* || ${buffer.hotlist.priority}>0||${buffer.num_displayed}>0 && ${buffer.hidden}==0 && ${buffer.active}>0"
```

#### different background color for servers buffers, display the current filter in iset, cut the name of the channels at 8 characters add a + then the hotlist. Channel's name with less than 8 character are filled with space to align the hotlist with the others
Courtesy of `r3m` on IRC

![r3m buflist](http://ircwhoisguard.com/2017-05-20-032740_205x697_scrot.png)

```
/set buflist.format.buffer "${if:${type}==server?${color:black,31}${format_number}${color:white}:${color:239}${format_number}${indent}${color_hotlist}}${if:${type}!=0&&${type}!=exec?${if:${cutscr:8,+,${name}}!=${name}?${cutscr:8,${color:${weechat.color.chat_prefix_more}}+,${name}}:${cutscr:8, ,${name}                             }}:${name}}${format_hotlist}${if:${buffer.full_name}==perl.iset? ${color:31}${buffer.local_variables.iset_filter}} ${color:31}${buffer.local_variables.buflist}"
/set buflist.format.buffer_current "${if:${type}==server?${color:*white,31}:${color:*white}}${hide:>,${buffer[last_gui_buffer].number}} ${indent}${color_hotlist}${name}${if:${buffer.full_name}==perl.iset? ${color:31}${buffer.local_variables.iset_filter}} ${color:31}${buffer.local_variables.buflist}"
/set buflist.format.hotlist_highlight "${color:163}"
/set buflist.format.hotlist_message "${color:229}"
/set buflist.format.hotlist_private "${color:121}"
/set buflist.format.number "${number}${if:${number_displayed}?.: }"
```

#### Combine merged buffer names down from many rows into one single row; Mark merged buffers with a prefix symbol; Shrink buffer names that exceed 12 characters in length and mark with a suffix symbol
Courtesy of Pinapl with help from r3m on IRC

![pinapl buflist](http://i.imgur.com/zBt6EGb.png)

When buffers are merged together, they all share one buffer number. If a buffer's ${buffer.number} is the same as the number of the next buffer ${buffer.next_buffer.number} or the previous buffer ${buffer.prev_buffer.number}, then it must be merged with that buffer. 

```
/set buflist.format.buffer "${if:${buffer.number}==${buffer.next_buffer.number} || ${buffer.number}==${buffer.prev_buffer.number}?+: }${format_number}${indent}${format_nick_prefix}${color_hotlist}${cut:12,+,${name}}"
/set buflist.format.display_conditions "${buffer.hidden}==0 && ${buffer.active}"
```