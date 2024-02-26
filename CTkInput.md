## Preview
![Screenshot 2024-02-26 212931](https://github.com/rudymohammadbali/ctk_components/assets/63475761/9cfce637-494d-48ad-87b1-b1ee7d3819bf)
![Screenshot 2024-02-26 212937](https://github.com/rudymohammadbali/ctk_components/assets/63475761/fca02d52-fbfc-4bb9-9952-7ecc8f4deaab)



## Example usage
```python
# CTkInput
my_input = CTkInput(master=app, width=250, height=35, icon_width=20, icon_height=20, border_width=1)
my_input.pack(padx=20, pady=20)
my_input.show_waring(border_color="red") # Create a warning input
my_input.password_input() # Create a password input
my_input.custom_input(icon_path, text=None, compound="right") # Create a custom input
# Call this function to reset input default
my_input.reset_default()
```

## Arguments
| Parameter | Description |
| --- | --- |
| `master` | The parent widget |
| `icon_width` | Width of the icon |
| `icon_height` | Height of the icon |
| `**kwargs` | Additional keyword arguments for the `CTkEntry` |

