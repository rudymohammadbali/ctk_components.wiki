## Preview

![alert_1](https://github.com/rudymohammadbali/ctk_components/assets/63475761/e4843ade-0144-4a44-b8f6-abaa40c7e2bb)
![alert_2](https://github.com/rudymohammadbali/ctk_components/assets/63475761/82edd821-ca36-4768-bd87-35f02ce85f4f)
![alert_3](https://github.com/rudymohammadbali/ctk_components/assets/63475761/b001149c-81cb-4a80-8e6c-59ad140e9f6b)

## Example usage
```python
# CTkAlert
alert = CTkAlert(state="info", title="title", body_text="body text", btn1="Ok", btn2="Cancel")
answer = alert.get() # get answer: This will return the user's response to the alert.
```

## Arguments

| Parameter | Description |
| --- | --- |
| `state` | The icon of alert (info: default, warning and error) |
| `title` | Title of alert |
| `body_text` | Message or body text of alert |
| `btn1` | The text on the first button (Ok: default)|
| `btn2` | The text on the second button (Cancel: default)|