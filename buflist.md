**IMPORTANT**: all these settings require WeeChat >= 1.8.

#### darken server and non-channel buffer (eg /script, /color buffer) , size of buffername is 12 chars:
/set buflist.format.buffer "${format_number}${indent}${format_nick_prefix}${if:${buffer.type}==1||${type}==0||${type}==server?${color:238}:${color_hotlist}}${cutscr:+12,+,${name}}${format_hotlist}