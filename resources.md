`resources` is a collection of helper functions to ease the import and export of objects.<br>
Below follows a list of useful functions.

`resources.image_from_url(url, *args, **kwargs)`
-----

This function can convert any web resource (image) into a `pyglet` supported image format.<br>
The returned object is a [genericSprite](https://github.com/Torxed/pyglet2d/wiki/genericSprite).<br>
Example:

```python
sprite = resources.image_from_url('https://hvornum.se/favicon.ico', x=10, y=10)
```

Will create a sprite from `https://hvornum.se/favicon.ico` and place it at `x=10, y=10`.