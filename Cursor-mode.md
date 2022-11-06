Cursor mode allows you to move around and interact with on-screen elements without requiring the use of a mouse. It is a little known feature in WeeChat due to it's somewhat limited functionality.

Default keybinds in cursor mode: https://weechat.org/files/doc/devel/weechat_user.en.html#key_bindings_cursor_context.

## Entering cursor mode

### By default

By default there are two ways to enter cursor mode:

1. Having mouse enabled and middle clicking anywhere in the terminal window to enter cursor mode at that point.
2. Use `/cursor go` command with a suitable argument. Usually this would be `/cursor go chat`.

### New bindings

To make entering cursor mode easier you could create a binding such as:
* `/key bind meta-c /cursor go chat` - binds alt+C to enter cursor mode in current chat window

## Opening URLs

It is possible to set up easy URL opening from cursor mode.

### Setup

You need a trigger:

```
/trigger add cursor_url hsignal chat_url_open "" "" "/exec -bg xdg-open '${_chat_word}'"
```

You need a keybinding:

```
/key bindctxt cursor @chat:u hsignal:chat_url_open
```

### screen

If you are running WeeChat inside `screen` and want to open links in a terminal browser in other screen windows, use this trigger instead:

```
/trigger addreplace cursor_url hsignal chat_url_open "" "" "/exec -bg screen -X screen elinks '${_chat_word}'"
```

(replace `elinks` with the terminal browser of your choice) ([screen reference](http://aperiodic.net/screen/quick_reference#scripting))

### OSX

If you're running WeeChat on OSX, use this trigger instead:

```
/trigger add cursor_url hsignal chat_url_open "" "" "/exec -bg open '${_chat_word}'"
```

### Windows (WSL)

If you're running WeeChat on Windows (WSL), use this trigger instead:

```
/trigger add cursor_url hsignal chat_url_open "" "" "/exec -bg wstart '${_chat_word}'"
```

### Usage

1. Enter cursor mode.
2. Navigate to a link in the chat area with arrow keys.
3. Press `u`.
4. Exit cursor mode.

## Opening URLs with mouse

You can use the same trigger from last section to also bind `ctrl-button1` to open links with

```
/key bindctxt mouse @chat:ctrl-button1 hsignal:chat_url_open
```

## Joining channels

It is possible to set up easy channel joining from cursor mode.

### Setup

You need a trigger:

```
/trigger add cursor_channel hsignal chat_channel_open "" "" "/join -server ${_buffer_localvar_server} ${_chat_word}"
```

You need a keybinding:

```
/key bindctxt cursor @chat:j hsignal:chat_channel_open
```

### Usage

1. Enter cursor mode.
2. Navigate to a channel name in the chat area with arrow keys.
3. Press `j`.
4. Exit cursor mode.

## Copy Text to Clipboard

### Setup

You need a trigger:

```
/trigger add cursor_copy hsignal cursor_copy "" "" "/exec -bg -stdin -name cursor_copy_xclip xclip -in -sel c -r; /exec -inclose cursor_copy_xclip ${_chat_line_message}" 
```

You need a keybinding:

```
/key bindctxt cursor @chat:c hsignal:cursor_copy
```
### Usage

1. Enter cursor mode.
2. Navigate to the line you want to copy with arrow keys.
3. Press `c`.
4. Exit cursor mode.