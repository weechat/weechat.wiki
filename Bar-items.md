**IMPORTANT**: all these items require WeeChat ≥ 3.6.

If you are using an older WeeChat Version, you will have to use the text_item.py script to create customise Items. You will have to add the "item name" to a bar you like, eg /fset weechat.bar.status.items "item_name"

#### Create an indicator for global filter, filter per buffer and shows if smart_filter is enabled or not (item name: filter_item)

```
/item addreplace filter_item "${buffer.type} == 0" "${if:${info:filters_enabled}==1?${color:yellow}:${color:243}}F${if:${buffer.filter}==1?${color:yellow}:${color:243}}@${if:${irc.look.smart_filter}==1?${color:yellow}SF}"
/trigger addreplace filter_refresh_for_item signal "*filters*" "" "" "/item refresh filter_item" "ok" "none"
/trigger addreplace filter_refresh_for_item_command_run command_run "/set irc.look.smart_filter *" "" "" "/item refresh filter_item" "ok" "none"
```

#### Create an Item to show if Cursor mode is ON (item name: cursor_mode)

```
/item addreplace cursor_mode "" "${if:${info:cursor_mode}==1?${color:yellow}--CURSOR MODE ON--}"
/trigger addreplace cursor_mode_for_item signal "cursor_*" "" "" "/item refresh cursor_mode" "ok" "none"
```

#### Create an Item to show beat time (internet time) (item name: beat)

```
/item addreplace beat "" "${plugins.var.beat}"
/trigger addreplace beat timer "60000;0;0" "" "" "/python eval weechat.command('','/mute /set plugins.var.beat ${color:244}${date:%H:%M} @%d' % int(((int(weechat.string_eval_expression('${date:%s}', {}, {}, {})) + 3600 *1 + 0) % 86400)/86.4 ))" "ok" "none"
/trigger addreplace beat_refresh_item timer "60000;60" "" "" "/item refresh beat" "ok" "none"
```

#### Create an indicator for the status of spell-dict (item name: my_spell_dict)

```
/item addreplace my_spell_dict "" "${if:${eval:${spell.dict.${buffer.full_name}}}!=?${if:${eval:${spell.check.enabled}}==1?${color:yellow}${eval:${spell.dict.${buffer.full_name}}}:${color:238}${eval:${spell.dict.${buffer.full_name}}}}:}"
/trigger addreplace my_spell_dict_for_item signal "window_switch;buffer_switch" "" "" "/item refresh my_spell_dict" "ok" "none"
/trigger addreplace my_spell_dict_for_item2 command_run "/spell enable;/spell disable;/spell toggle" "" "" "/item refresh my_spell_dict" "ok" "none"
```

#### Create an Item to show title name in buffer from type == 1 (eg fset, script) (item name: my_buffer_title)

```
/item addreplace my_buffer_title "${window.buffer.type} == 1" "${window.buffer.title}"
/trigger addreplace my_buffer_title_for_item signal "window_switch;buffer_switch" "" "" "/item refresh my_buffer_title" "ok" "none"
```

#### Create an Item to show cpu-temp on an RaspberryPi (update every 10 mins and runs an external command to get temp!) (item name: temp) 

```
/item addreplace temp "" "${plugins.var.temp}"
/trigger addreplace temp timer "600000;0;0" "" "" "/exec -pipe \"/mute /set plugins.var.temp ${color:244}\" vcgencmd measure_temp"
/trigger addreplace temp_refresh_item timer "600000;60" "" "" "/item refresh temp" "ok" "none"
```

#### Create an Item to show mouse status (yellow = enabled / dimmed = disabled) (WeeChat ≥4.2.0) (item name: my_mouse)

```
/item addreplace my_mouse "" "${if:${info:mouse}?${color:yellow}:${color:243}}M"
/trigger addreplace my_mouse_refresh_for_item signal "mouse_*" "" "" "/item refresh my_mouse" "ok" "none" 
```

#### Create an Item to show the Lag indicator with one decimal place (item name: lag_2dig)

```
/item add lag_2dig "" "${plugins.var.lag}"
/trigger addreplace lag timer "1000;0;0" "" "" "/python eval weechat.command('','/mute /eval /set plugins.var.lag ${if:${lag}?Lag ${color:${irc.color.item_lag_finished}}${cut:3,,${lag}}:\"\"}')"
/trigger add lag_refresh_item timer "1000;60" "" "" "/item refresh lag_2dig"
```
