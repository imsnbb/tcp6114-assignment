# modules tree
- ui_signin
    - ui_login
    - ui_signup

- ui_home
    - ui_send_msg
    - ui_view_msgs
        - ui_view_msg

# calls restrictions
## top level ui function
- can use `ui_freeze_clear` directly after output explicity displayed in the function itself

## sub ui functions
- can use `ui_clear_console` when transitioning from input to output
- can use `ui_freeze_clear` directly after output

# info
- `ui_clear_console` signifies
    - start of ui_function
    - transition between input and output

- `ui_freeze_clear` signifies
    - end of a ui function
