**IMPORTANT**: all these settings require WeeChat >= 1.8.

### How do I...

#### Group irc channels under each respective server

There are two ways to do this depending on if you just want to change the order in the buflist and not change the buffer numbers, or if you want the buffers ordered by server as well.

##### To just change the buflist order

Run `/set buflist.look.sort "irc_server.name,irc_channel.type,number,-active"`

##### To reorder the buffers, which also changes the order in the buflist

First you need to ungroup the server buffers in the buflist so they don't appear together. You can do this in one of two ways:

1. Unmerge the server buffers, so they appear as separate buffers with individual buffer numbers. Do this by running `/set irc.look.server_buffer independent`.
2. If you rather still want the server buffers merged into one buffer you can instead just change where the server buffers are placed in the buflist. Do this by running `/set buflist.look.sort "irc_server.name,number,-active"`. Note that this sorts the servers alphabetically. If you want the servers sorted a different way, you will have to go for option 1 instead.

Then you need to reorder the buffers so the channel buffers appear under the correct server buffer. You can choose between two ways to do this:

1. Set new buffers to appear under the correct server by running `/set irc.look.new_channel_position near_server` and `/set irc.look.new_pv_position near_server`. This will make new buffers be placed under the correct server buffer. It will not move existing buffers however, so you will have to do that manually with `/buffer move`.
2. Install the `autosort.py` script by running `/script install autosort.py`. This will automatically place both existing and new buffers under the correct server. It is possible to configure the sorting (see `/help autosort` after installing it).

#### Change current buffer foreground color

In `buflist.format.buffer`, replace `${color_hotlist}` with `${if:${current_buffer}?${color:green}:${color_hotlist}}`. Otherwise `${color_hotlist}` overrides the foreground color you try to set in `buflist.format.buffer_current`.

#### Hide server buffers merged with core buffer

From the weechat documentation. "Show if: not hidden && ((not a server buffer && not the core buffer) || currently focused buffer)"

```
/set buflist.look.display_conditions "${buffer.hidden}==0 && ((${type}!=server && ${buffer.full_name}!=core.weechat) || ${buffer.active}==1)"
```

#### Hide inactive buffers

`${buffer.hotlist.priority}` is zero when a buffer isn't on the hotlist

Example - Hide hidden (`/buffer hide`) buffers unless there's activity:

```
/set buflist.look.display_conditions "${buffer.hidden}==0 && ${buffer.hotlist.priority}!=0"
```

#### Close buffers with middle mouse click

```
/set weechat.look.mouse on
/key bindctxt mouse @item(buflist):button3 /buffer close ${full_name}
```

#### Letters for buffers 11-20

From the Wiretree example below. This is basically a long `if 11 x, if 12 y, if...`

```
/set buflist.format.number "${if:${number}<10||${number}>20?${number}:${if:${number}==10? 0:${if:${number}==11? Q:${if:${number}==12? W:${if:${number}==13? E:${if:${number}==14? R:${if:${number}==15? T:${if:${number}==16? Y:${if:${number}==17? U:${if:${number}==18? I:${if:${number}==19? O:${if:${number}==20? P}}}}}}}}}}}}"
```

#### Change color of unjoined IRC channel buffers

Prepend to `buflist.format.name` the following:

```
${if:${buffer.local_variables.type}==channel&&${irc_channel.nicks_count}==0?${color:245}:}
```

### Community premades

#### A complex example

A very beautiful, but complex buflist (provided as command and in a more readable form)
Courtesy of `squigz` on IRC

##### Notes: #####
-This setup has not been tested in some time and likely has broken with updates to buflist. Furthermore, the author no longer uses buflist, and can't offer any support. Provided now for inspiration for custom buflist setups
-Mouse interaction with the buflist does not work, due to the separators
-The separator (───────) is currently 20 characters wide, which means your buflist bar has to be this wide. Variable width will be added later
-The WeeChat setup pictured also uses the `buflist.look.sort` setting to sort disconnected servers after others. This, however, can result in non-intuitive buffer movement, due to this not actually changing the buffer number. 

![squigz buflist](http://i.imgur.com/wSBlEQu.png)

```
/set buflist.look.sort irc_server.disconnected,number

/set buflist.format.buffer ${if:${type}==server?${if:${window[gui_current_window].buffer.local_variables.server}==${buffer.local_variables.server}?${color:lightblue}────────────────────${\n}${color:lightblue}${if:${irc_server.is_connected}?${color:green}:${color:lightred}}• ${color:lightblue}${name}${format_hotlist}:${color:237}────────────────────${\n}${color:237}${if:${irc_server.is_connected}?${color:green}:${color:lightred}}• ${color:237}${name}}${format_lag}${format_hotlist}:}${if:${type}=~(channel|private)?${color:237}${indent}${color_hotlist}${name}${format_hotlist}:}${if:${type}!~(channel|private|server)?${color:237}  ${name}:}

/set buflist.format.buffer_current ${if:${type}==server?${if:${window[gui_current_window].buffer.local_variables.server}==${buffer.local_variables.server}?${color:lightred}────────────────────${\n}${color:lightred}${if:${irc_server.is_connected}?${color:green}:${color:lightred}}• ${name}${format_hotlist}:${color:237}────────────────────${\n}${color:237}${if:${irc_server.is_connected}?${color:green}:${color:lightred}}• ${name}}${format_lag}${format_hotlist}:${if:${type}=~(channel|private)?${color:lightblue}│ ${name}:${if:${type}!~(channel|private|server)?${color:lightblue} ${name}:}}}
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
        ${if:${window[gui_current_window].buffer.local_variables.server}==${buffer.local_variables.server}?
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

#### Different colors for server buffers

Also some buffers have its own background color (##android-de*, #weechat*, #debian*)
Courtesy of `jokrebel` on IRC

![jokrebel buflist](https://i.imgur.com/WF1EZU7.jpg)

```
/set buflist.format.indent "├"
/set buflist.format.buffer_current "${color:,88}${cut:20,,${format_buffer}<<<<<<<<<<<<<<<<<}"
/set buflist.format.buffer "${format_number}${indent}${format_nick_prefix}${if:${buffer.type}==1||${type}==0?${color:23}:${color_hotlist}${if:${type}==private?${color:104,238}:${color_hotlist}${if:${type}==server?${color:10,89}:${color_hotlist}}${if:${buffer.name}=*freenode.#weechat*||${buffer.name}=*freenode.##android-de*||${buffer.name}=*freenode.#debian*?${color:,16}:${color:hotlist}}}}${cutscr:+15,+,${name}}${format_hotlist}"
```

#### Wiretree example

This config adds a tree to the left showing buffer hierarchy. If using 'meta-0' to open buffer 10 and meta-[qwertyuiop] to open buffers 11-20 (meta-q=11, meta-w=12, meta-e=13, etc), reflect that in the buflist numbering.
Inspired by jokrebel's use of '├' in their buflist config above this one

The sorting is handled by the script autosort.py.

Courtesy of Pinapl on IRC

![PinaplBuflist2](http://i.imgur.com/BOoCIZH.png)

Sep-23 - Added color settings; Having to apply this config from here taught me how important those are!
Jul-28 - Updated buflist.format.indent to work better with merged buffers

```
/set irc.look.server_buffer independent
/set buflist.look.sort number
/set buflist.format.buffer "${color_hotlist}${format_number}${if:${buffer.name}=~^server?${if:${buffer.prev_buffer.number}==${buffer.number}?├:┬}:${if:${type}==channel||${type}==private?: }}${indent}${color_hotlist}${format_nick_prefix}${cut:15,…,${name}} ${hotlist}"
/set buflist.format.buffer_current "${color:magenta}>>${if:${type}==server?${color:brown,default}:${color:cyan,default}}${if:${buffer.name}=~^server?${if:${buffer.prev_buffer.number}==${buffer.number}?├:┬}:${if:${type}==channel||${type}==private?: }}${indent}${color_hotlist}${format_nick_prefix}${cut:15,…,${name}} ${hotlist}"
/set buflist.format.indent "${color:brown}${if:${merged}?${if:${buffer.prev_buffer.number}!=${buffer.number}?│┌:${if:${buffer.next_buffer.number}==${buffer.number}?│├:${if:${buffer.next_buffer.name}=~^server||${buffer.next_buffer.number}<0?└┴:├┴}}}:${if:${buffer.active}>0?${if:${buffer.next_buffer.name}=~^server?└:${if:${buffer.next_buffer.number}>0?├:└}}:${if:${buffer.next_buffer.name}=~^server? :│}}}─"
/set buflist.format.number "${if:${number}<10||${number}>20?${number}:${if:${number}==10? 0:${if:${number}==11? Q:${if:${number}==12? W:${if:${number}==13? E:${if:${number}==14? R:${if:${number}==15? T:${if:${number}==16? Y:${if:${number}==17? U:${if:${number}==18? I:${if:${number}==19? O:${if:${number}==20? P}}}}}}}}}}}}"
```

Hotlist colors:

```
/set buflist.format.hotlist_highlight ${color:148}
/set buflist.format.hotlist_low ${color:white}
/set buflist.format.hotlist_message ${color:magenta}
/set buflist.format.hotlist_none ${if:${type}==server?${color:brown}:${color:cyan}}
/set buflist.format.hotlist_private ${color:226}
```

#### Wiretree-blue example

Courtesy of Pinapl on IRC

![PinaplBuflistBlue](https://i.imgur.com/xwTA1XO.png)

I have made many modifications to my buflist since the above wiretree config was written. 

In this example, freenode.#weechat is the active buffer. Foonetic.#xkcd, OFTC.#bitlbar, and OFTC.#bitlbee have new messages in them. Bitlbee command channels (&bitlbee, &discord...) are merged, as are server buffers freenode and Gitter, and channels freenode.#termux and Gitter.#termux/termux.

The new settings:

```
/set irc.look.server_buffer independent
/set buflist.look.sort number
/set buflist.format.buffer "${color_hotlist}${format_number}${if:${buffer.name}=~^server?${color:136}${if:${buffer.prev_buffer.number}==${buffer.number}?├:┬}:${if:${type}==channel||${type}==private?: }}${color:136}${indent}${color_hotlist}${format_nick_prefix}${format_name} ${if:${buffer.hotlist.3|count}?${buffer.hotlist.3|count}}${if:${buffer.hotlist.2|count}?${if:${buffer.hotlist.3|count}?,}${buffer.hotlist.2|count}}${if:${buffer.hotlist.1|count}?${if:${buffer.hotlist.3|count}||${buffer.hotlist.2|count}?,}${if:${buffer.hotlist.1|count}>=10000?${cut:2,k,${buffer.hotlist.1|count}}:${if:${buffer.hotlist.1|count}>=1000?${cut:1,k,${buffer.hotlist.1|count}}:${buffer.hotlist.1|count}}}}"
/set buflist.format.buffer_current "${if:${type}==server?${color:black,136}:${color:black,cyan}}${format_number}${if:${buffer.name}=~^server?${if:${buffer.prev_buffer.number}==${buffer.number}?├:┬}:${if:${type}==channel||${type}==private?: }}${indent}${format_nick_prefix}${format_name}"
/set buflist.format.indent "${if:${merged}?${if:${buffer.prev_buffer.number}!=${buffer.number}?│┌:${if:${buffer.next_buffer.number}==${buffer.number}?│├:${if:${buffer.next_buffer.name}=~^server||${buffer.next_buffer.number}<0?└┴:├┴}}}:${if:${buffer.active}>0?${if:${buffer.next_buffer.name}=~^server?└:${if:${buffer.next_buffer.number}>0?├:└}}:${if:${buffer.next_buffer.name}=~^server? :│}}}─"
/set buflist.format.name "${cut:15,…,${if:${type}==server&&${info:irc_server_isupport_value,${name},NETWORK}?${info:irc_server_isupport_value,${name},NETWORK}:${name}}}"
/set buflist.format.nick_prefix "${color_nick_prefix}${nick_prefix}"
/set buflist.format.number "${if:${number}<10||${number}>30?${number}:${if:${number}==10? 0:${if:${number}==11? Q:${if:${number}==12? W:${if:${number}==13? E:${if:${number}==14? R:${if:${number}==15? T:${if:${number}==16? Y:${if:${number}==17? U:${if:${number}==18? I:${if:${number}==19? O:${if:${number}==20? P:${if:${number}==21?J1:${if:${number}==22?J2:${if:${number}==23?J3:${if:${number}==24?J4:${if:${number}==25?J5:${if:${number}==26?J6:${if:${number}==27?J7:${if:${number}==28?J8:${if:${number}==29?J9:${if:${number}==30?J0}}}}}}}}}}}}}}}}}}}}}}"
```

Hotlist colors:

```
/set buflist.format.hotlist_highlight ${if:${type}==server?${color:yellow}:${color:10}}
/set buflist.format.hotlist_low ${color:39}
/set buflist.format.hotlist_message ${color:81}
/set buflist.format.hotlist_none ${if:${type==server?${color:136}:${color:31}}
/set buflist.format.hotlist_private ${if:${type}==server?${color:yellow}:${color:10}}
```

#### Inactive buffers hidden

Darken server and non-channel buffer (eg /fset, /script, /color buffer...), size of buffer name is limited to 15 chars, and buffers without action will be hidden to shorten the list (excludes all weechat related channels):

![nils_2 buflist](https://i.imgur.com/nqSJ0cI.png)

```
/set buflist.format.buffer "${if:${buffer.number}==${buffer.next_buffer.number} || ${buffer.number}==${buffer.prev_buffer.number}?${color:white}♻: }${format_number}${indent}${format_nick_prefix}${if:${buffer.type}==1||${plugin}==python||${type}==0||${type}==server?${color:238}:${color_hotlist}}${cutscr:+15,+,${format_name}}${format_hotlist}"
/set buflist.format.buffer_current "${color:,237}${if:${buffer.number}==${buffer.next_buffer.number} || ${buffer.number}==${buffer.prev_buffer.number}?${color:white}♻: }${format_number}${format_nick_prefix}${color_hotlist}${indent}${cutscr:+15,+,${format_name}}"
/set buflist.look.display_conditions "${buffer.type}==1 || ${type}==server && ${buffer.active}>0 || ${type}==private || ${type}==debug || ${buffer.full_name}==core.weechat && ${buffer.active}>0 || ${type}==private || ${type}==debug || ${plugin}==python || ${buffer.name}=*freenode.#glowing-bear || ${buffer.name}=*freenode.#wee* || ${buffer.name}=*hackint.#weechat* || ${buffer.hotlist.priority}>0 || ${buffer.num_displayed}>0 && ${buffer.hidden}==0 && ${buffer.active}>0"
```

#### r3m's buflist

The buflist is split in two sections. The sections can be resized individually. The buffer name of a buffer can be scrolled. You can fold servers and a lot more. Visit [https://gist.github.com/pascalpoitras/8406501](https://gist.github.com/pascalpoitras/8406501)

![r3m buflist](https://i.imgur.com/vgQlMJE.png)

#### Combine merged buffers with prefix

Combine merged buffer names down from many rows into one single row; Mark merged buffers with a prefix symbol; Shrink buffer names that exceed 12 characters in length and mark with a suffix symbol
Courtesy of Pinapl with help from r3m on IRC

![pinapl buflist](http://i.imgur.com/zBt6EGb.png)

When buffers are merged together, they all share one buffer number. If a buffer's ${buffer.number} is the same as the number of the next buffer ${buffer.next_buffer.number} or the previous buffer ${buffer.prev_buffer.number}, then it must be merged with that buffer. 

```
/set buflist.format.buffer "${if:${buffer.number}==${buffer.next_buffer.number} || ${buffer.number}==${buffer.prev_buffer.number}?+: }${format_number}${indent}${format_nick_prefix}${color_hotlist}${cut:12,+,${name}}"
/set buflist.look.display_conditions "${buffer.hidden}==0 && ${buffer.active}"
```