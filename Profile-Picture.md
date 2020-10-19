When requesting a profile picture using `GodotcordImageManager.request_profile_picture(user_id, size, object, callback)` only the image data as bytes is returned in the `profile_image` Signal.
I tried giving an Imagetexture as a parameter for the signal but Godot doesn't allow that currently.
The following is a possible method to convert the image data to an ImageTexture, which you can add to a sprite.

```GDScript
func _profile_image_callback(user_id, img_data):
	var img = Image.new();
	img.create_from_data(SIZE, SIZE, false, Image.FORMAT_RGBA8, img_data);
	
	var texture = ImageTexture.new();
	texture.create_from_image(img);
	
	#add texture to sprite
```