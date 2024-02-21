## Preview

![ctk_notification_1](https://github.com/rudymohammadbali/ctk_components/assets/63475761/4f179a62-9df2-4cae-97eb-77551a40102f)
![ctk_notification_2](https://github.com/rudymohammadbali/ctk_components/assets/63475761/81d55707-821c-4679-b2cf-14d37f09e8f1)
![ctk_notification_3](https://github.com/rudymohammadbali/ctk_components/assets/63475761/bbe6422e-aa43-43e6-b24a-91d560079a86)
![ctk_notification_4](https://github.com/rudymohammadbali/ctk_components/assets/63475761/8bea0329-89db-4619-b5cd-17276d811b1d)

## Example usage
```python
# CTkNotification
CTkNotification(master=app, state="info", message="message", side="right_bottom") # This will display a notification at the right bottom of the app.
```

## Arguments
| Parameter | Description |
| --- | --- |
| `master` | Set parent window, the widget will spawn at right bottom of the parent window |
| `state` | The icon of alert (info: default, warning and error) |
| `message` | Message or body text of notification |
| `side` | The position where the widget should be displayed (right_bottom: default)|