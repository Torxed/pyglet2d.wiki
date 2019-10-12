```
windowWrapper(pyglet.window.Window)
  __init__(width, height, fps=True|False)
    width - sets the width of the window
    height - sets the height of the window
    fps - Toggles FPS counter on/off for the window.

  add_page(name, batch)
    name - Name of the batch (ID used to fetch it later)
    batch - pyglet.graphics.Batch object connected to the name

  swap_page(name)
    name - Sets the current active page to this batch (changes render "buffer")

  add_layer(name)
    name - Creates a new layer with this ID

  remove_layer(name)
    name - Deletes a layer with this name

  t_add_sprite(name, sprite_obj, sprite_parameters):
    name - The ID to store the sprite as
    sprite_object - A type "pointer" to which object to instanciate
    sprite_parameters - The parameters to give to the sprite object upon initialization

  add_sprite(self, name, sprite_obj)
    name - The ID to store the sprite as
    sprite_obj - A already initiated sprite object of any kind

  post_setup
    called right after the window is initiated. Useful if you
    need to access objects before the first render but after
    they've all been setup by the __init__

  pre_render
    called every frame just before render()

  render
    Force a re-render of the window. This is already done at the maximum
    possible framerate, should never need to call render()

  run
    start the endless loop keeping everything active
```

