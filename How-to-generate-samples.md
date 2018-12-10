# How to generate samples

It is advised to start with the provided template scene (scenes/template.blend). It is advisable, to start the scene from the terminal (`blender template.blend`) to be able to monitor the addon's process and to inspect errors. There is a simple screwdriver object included in the template scene already.

Additional objects can be added. They have to be added to an object group via the Groups section in the Object tab of the objects properties.

Under the World tab of the properties Panel, the parameters of the SampleGenerator addon can be found. Choose the right Object Group from the menu. Set the number of object images that are to be generated and adjust any other parameters to your liking.

Hit 'Generate Samples'. Another Window appears again showing the chosen parameters. Press 'Generate Samples' again to start the sample generation process. Blender becomes unresponsive during this process. If blender was started from the terminal, the sample generation process can be monitored there.

Object images are by default created on transparent backgrounds and should be inserted into background images to become more useful as training images.
This can be achieved with the `util/paste_rendered.py` script.
Sample usage:

`python paste_rendered.py --i /path/to/rendered_object_images/ --bg /path/to/background/images/ --n number_of_images_to_be_generated --o /output/path/` 