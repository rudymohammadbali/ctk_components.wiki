## Preview

![ctk_banner_1](https://github.com/rudymohammadbali/ctk_components/assets/63475761/be0c18a9-1f85-485e-a927-8f9b8f311cc0)
![ctk_banner_2](https://github.com/rudymohammadbali/ctk_components/assets/63475761/965167f2-41d4-4359-901c-6d11ff1d99ff)
![ctk_banner_3](https://github.com/rudymohammadbali/ctk_components/assets/63475761/d225ed11-7998-452e-bb9f-68a43c1befd5)
![ctk_banner_4](https://github.com/rudymohammadbali/ctk_components/assets/63475761/bf78a2a8-2a7e-4d9a-a180-85c35d0c6bdb)


## Example usage
```python
# CTkBanner
banner = CTkBanner(master=app, state="info", title="title", btn1="Action 1", btn2="Action 2", side="right_bottom")
answer = banner.get() # get answer: This will return the user's response to the banner.
```

## Arguments
| Parameter | Description |
| --- | --- |
| `master` | Set parent window, the widget will spawn at right bottom of the parent window |
| `state` | The icon of alert (info: default, warning and error) |
| `title` | Title of alert |
| `btn1` | The text on the first button (Ok: default)|
| `btn2` | The text on the second button (Cancel: default)|
| `side` | The position where the widget should be displayed (right_bottom: default)|