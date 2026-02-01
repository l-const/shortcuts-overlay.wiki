<h1 align="center">Welcome to the shortcuts-overlay wiki! </h1>
<div align="center">
 <img src="https://github.com/l-const/shortcuts-overlay/blob/main//logo.svg"><img/>
</div>
Here is a demo:


https://github.com/user-attachments/assets/de8cc459-adf7-46a4-a9c8-fe2fa0889a26


and a screenshot:

![No blur with rounded corners](https://github.com/l-const/shortcuts-overlay/blob/main/assets/corner-radius-clipping-no-blur.png)

## Troubleshooting:

```
RUST_LOG=debug  shortcuts-overlay
```


## Configuration:

Example: purple background color with different dimensions:

![Purple background two columns](https://github.com/l-const/shortcuts-overlay/blob/main/assets/purple-background-two-columns.png)


You can adjust the relevant values on the **overlay-config.toml** and the overlay's appearance will change on the next draw/invocation.

```toml
# Shortcuts Overlay Configuration File
#

# This is an example configuration file. To use it, copy it to:
# /usr/share/shortcuts-overlay/overlay-config.toml
#
# Example:
#   cp overlay-config.toml /usr/share/shortcuts-overlay/overlay-config.toml



# Background color in hex format (RGB)
# Default: "#000000" (black)
# Example frosted glass dark: "#32373C"
background_color = "#32373C"

# Text color in hex format (RGB)
# Default: "#ffffff" (white)
text_color = "#ffffff"

# Font size in pixels
# Default: 9.0
# Recommended range: 8.0-13
font_size = 11.0
# Enable/disable blur effect for frosted glass appearance
# Default: true
apply-blur = true
# values: bottom, top, topleft, topright, bottomleft, bottomright
anchor = "center"

# in pixles
width = 1200

# in pixles
height = 800
# in pixels
corner_radius = 16.0


```
