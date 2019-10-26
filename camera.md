Camera movements are built-in to the window.<br>
Accessing it is done via the `window` object's `self.camera`.

```python
class window(windowWrapper):
	def __init__(self):
		super(window, self).__init__(vsync=False, fps=True)

		self.add_sprite('button', genericInteractive(label='Click me', x=64, y=self.height-64))

	def key_W(self, symbol, event, modifiers, *args, **kwargs):
		self.camera.move(0, 1)
```

This will move the camera whenever W is pressed.