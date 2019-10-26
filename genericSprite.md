`genericSprite` is a abstraction class of [pyglet.sprite.Sprite](https://pyglet.readthedocs.io/en/stable/modules/sprite.html) that adds additional functionality on top. All iriginal functionality is still there, just some helpers along the way.

genericSprite(texture=None, parent=None, moveable=True, *args, **kwargs)
----
 * texture - Anything supported by [ImageObject](https://github.com/Torxed/pyglet2d/wiki/ImageObject) will work.
 * parent - Not used as of now
 * moveable - Currently not in use
 * *args / **kwargs - Are passed to `pyglet.sprite.Sprite` filtered by what is defined in the [docs](https://pyglet.readthedocs.io/en/stable/modules/sprite.html#pyglet.sprite.Sprite)

resize(width, height)
---
Resizes the object using scale for itself and resizes fonts etc accordingly inside.
 * width - the new width in pixels
 * height - the new height in pixels

update()
----
Called before each render-frame

pre_render()
----
Called just before each `render()` call.

dummy_draw()
---
When the sprite contains no renderable content, this function replaces `render()`.<br>
This is so that we can preserve the behavior of the sprite (rotate, move, collisions etc, without having to render it)

rotate(deg, adjust_anchor=True)
---
Rotates the sprite additional `deg` from the current rotation.<br>
By default, `adjust_anchor` tells the sprite to rotate from the center and adjust the anchor to the new position as well. **TODO:** This breaks `mouse_inside` because it will have a offset on `sprite.x` and `sprite.y` to take into account.

move(dx, dy)
---
Move the sprite a certain amount of pixels from the current position.<br>
*(Note: **not** absolute positioning, it's relative from the current `x,y`)*

 * dx - Amount of pixels to move in the X direction, from the current position.. 
 * dy - Amount of pixels to move in the Y direction, from the current position.

hover(x,y)
---
When `mouse_inside()` triggers `True`, this function is called whenever the mouse is moved over the object, and tells which position (absolute to the window's cordinates) the mouse is currently.
 * x - Mouse absolute X position in the window.
 * y - Mouse absolute Y position in the window.

hover_out(x,y)
----
When the mouse leaves the object *(`mouse_inside()` no longer triggers `True`)*, this function is called.
 * x - Mouse absolute X position in the window.
 * y - Mouse absolute Y position in the window.

mouse_inside(x, y, mouse_button)
----
This function is called every time the mouse moves, the `window` will iterate over every active sprite, and call the `mouse_inside()` to determinate if we're over a object.
 * x - Mouse absolute X position in the window.
 * y - Mouse absolute Y position in the window.
 * mouse_button - Which mouse button was pressed (if it's pressed)

render()
---
Called every render-sequence, usually just do `self.draw()` but can be overridden to do more.