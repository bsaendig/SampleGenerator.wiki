# Installation
First clone the SampleGenerator Addon to a location of your choice.
```
cd /location/of/your/choice
git clone https://github.com/bsaendig/SampleGenerator.git
```
The SampleGenerator Addon needs Blender version 2.79b which should be available in Ubuntu's Software center or can be downloaded from [https://www.blender.org/download/](https://www.blender.org/download/).\
Remove any previous versions of blender. (`sudo apt-get remove blender`). Extract the archive if you downloaded it and add it to your PATH if you choose to.

After the blender installation, navigate to Blender's addon directory. (either at the standard installation location `/usr/share/blender/2.79/scripts/addons' or where you extracted the archive) and of create a link of the blender_addon folder in the SampleGenerator repository.
```
cd /usr/share/blender/2.79/scripts/addons
sudo ln -s /location/of/your/choice/SampleGenerator/blender_addon/ ./SampleGenerator
```

You should now be able to load the Addon in any of your blender files.