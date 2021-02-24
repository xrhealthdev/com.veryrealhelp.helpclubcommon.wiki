# World Setup Guide

Setting up a world project to use WorldInfo style bundles.

## Prerequisites


Install Git (required for package dependencies)

## Step 1- Add Help Club Common Package Dependency (current as of version 0.7.7)

Refer to the [README.md in the Help Club Common repository](https://github.com/Very-Real-Help-LLC/com.veryrealhelp.helpclubcommon).

Run HCC update to check for updates

Open Help Club Utility

## Step 2- Add Asset Bundle Browser Package Dependency

![1](https://user-images.githubusercontent.com/18652629/108900326-58e44600-75ce-11eb-87c2-c587ac2b2a7b.png)![2](https://user-images.githubusercontent.com/18652629/108900830-f50e4d00-75ce-11eb-87e7-d94bb8151799.png)


## Step 3- Create WorldInfo File

![world info](https://user-images.githubusercontent.com/18652629/108900945-1a9b5680-75cf-11eb-8db2-ddf16e380428.jpg)

## Step 4- Set WorldInfo Attributes

![3](https://user-images.githubusercontent.com/18652629/108901533-d65c8600-75cf-11eb-97a9-6645f5c309b1.jpg)


## Step 5- Create Render Settings File

![render1](https://user-images.githubusercontent.com/18652629/108902845-74048500-75d1-11eb-8746-e467f1726202.jpg)

## Step 6 - Copy Render Settings From Active Scene

![5](https://user-images.githubusercontent.com/18652629/108904418-50423e80-75d3-11eb-9134-bf8f807135b4.png)![4](https://user-images.githubusercontent.com/18652629/108904450-589a7980-75d3-11eb-8da5-c531171e0790.png)


## Step 7 - Create the 3 Asset Bundles

Drag the scene file into the “Asset Bundle Browser” window. All assets will appear on the right side of the window. Shift/select all assets except for the project scene file and drag to the left side of the “Asset Bundle Browser” in order to create a new bundle. Rename this bundle “<projectname with no spaces>_stuff” Then rename the bundle with the scene file <projectname with no spaces>_scene. Ex: gameroom_stuff, gameroom_scene.

![asset](https://user-images.githubusercontent.com/18652629/108900099-1458aa80-75ce-11eb-9bf5-124e0368bd5d.jpg)

### Scene Bundle
The scene should be in a bundle by itself.

![6](https://user-images.githubusercontent.com/18652629/108904715-b5962f80-75d3-11eb-93b2-312078dc0ab3.png)



### Info Bundle
The Info bundle will contain the WorldInfo asset and the portal texture that it references. Place ReflectionProbe_0, world info file, and the portal preview image in the info bundle

![7](https://user-images.githubusercontent.com/18652629/108904752-c050c480-75d3-11eb-90dc-13822f1d8c9c.jpg)


### Stuff Bundles
All remaining assets in-use should be included in other stuff bundles, including the Render Settings asset.
There is no limit to the number of stuff bundles.

![8](https://user-images.githubusercontent.com/18652629/108905442-90ee8780-75d4-11eb-9748-a4236abbea9a.png)


# NOTE: 
After a lightbake is performed, you will find assets automatically placed in the scene folder. You will most likely have to place “reflectionprobe_0” back into the info bundle, then everything else besides the scene file back into the stuff bundle

## Step 8 - Automation
As of writing this documentation, automation is still under active development and needs to be implemented by either Callum or Tanner.
Experimental Automation Setup

![9](https://user-images.githubusercontent.com/18652629/108905542-ad8abf80-75d4-11eb-96a7-9d081c840f7f.png)


