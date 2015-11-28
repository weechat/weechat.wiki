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