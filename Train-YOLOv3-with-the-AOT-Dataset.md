📚 This guide explains the details of how to train YOLOv3 with the AOT Dataset 🚀. UPDATED 26 August 2021.

# Create training data with YOLO format

First of all, we need to create a directory to store training data. All necessary support functions have been explicitly installed in the custom class `Yolo_Data`


This custom class will allow you to browse through all the brothers on each flight, generate a name and link to that photo, and generate labels. Each label will correspond to an image with the same name, placed in the same folder, containing all bounding box positions for all detected objects in the image, one row per object in the Yolo data format. For example:

<center>

`0 0.416757 0.161181 0.118607 0.202323`

</center>

If you are wondering what these cryptic numbers are, these are actually stored in a specific format usually known as **YOLO format**.

<center>

`object-id center_x center_y width height`

</center>

`center_x` and `center_y` represents the center point of the bounding box. But they are normalized to range between 0 and 1 by dividing by the width and height of the image.For example, (0.25,0.75) is the point located at 25% of the width and 75% of the height. We can multiply this number (0.25,0.75) by the original width and height of the image to get the real point. In fact, we will be doing this at the end after inference to draw the predictions on the image.Generally it is easier for the network to predict values between 0 and 1 than random coordinate values.width and height represents the width and height of the bounding box. Again normalized to the range 0 to 1 dividing by the original width and height of the image.The generated annotation text file will contain each line like the above for each bounding in the image and one text file for each image.

# Create training file path and labels

At the end of this process, we will have a complete `training folder` with all the images and corresponding `labels` for each image. This is accomplished by copying the images from the `origin directory` to the `train directory`, generating the corresponding `text label file` for those images, and I have limited to using only images with at least one `detected object` to save processing time. Finally, information about the `trained images` will be saved to `train.txt`.

**DarkNet** expects `train.txt`, which is a text file listing all the images that are going to be used for `training`, and `test.txt` - this file will have the list of the images that will be used for validation.. Generally people use 60-90% of the total dataset for training and keep the remaining for `testing/validation`. There is no real consensus here on the numbers. It depends on the situation. Here, I set the ratio as 70% for `training` and 30% for `testing`.

If everything went as planned double click on `train.txt` or `test.txt` on the left side **File Explorer** and it should look like this.

<center>

![](https://raw.githubusercontent.com/VuongTuanKhanh/Funix-Capstone-Project/main/images/train_txt.png)

</center>

# Modify Configuration Files

Now comes the fun part! It is time to create our very own custom object detector, all within the cloud for free! The options are endless for what objects/classes you can make your detector detect. So think of something creative or just follow along with what I create. It is up to you!

This requires a couple tricks and tips so make sure to follow along closely with the rest of the tutorial.

In order to create a custom **YOLOv3** detector we will need the following:

*   Custom `.cfg` file
    * I recommend having `batch = 64` and `subdivisions = 16` for ultimate results. If you run into any issues then up `subdivisions` to 32.
    * Make the rest of the changes to the `cfg` based on how many classes you are training your detector on.

    * Optional: In each of the three yolo layers in the `cfg`, change one line from random = 1 to random = 0 to speed up training but slightly reduce accuracy of model. Will also help save memory if you run into any memory issues.
    * You can use the following configuration:

<details>


```bash
%%file ./cfg/yolov3.cfg

[net]
# Testing
batch=64
subdivisions=64
# Training
batch=64
subdivisions=64
width=416
height=416
channels=3
momentum=0.9
decay=0.0005
angle=0
saturation = 1.5
exposure = 1.5
hue=.1

learning_rate=0.001
burn_in=1000
max_batches = 2000
policy=steps
steps=1600,1800
scales=.1,.1

[convolutional]
batch_normalize=1
filters=32
size=3
stride=1
pad=1
activation=leaky

# Downsample

[convolutional]
batch_normalize=1
filters=64
size=3
stride=2
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=32
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=64
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

# Downsample

[convolutional]
batch_normalize=1
filters=128
size=3
stride=2
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=64
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=128
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=64
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=128
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

# Downsample

[convolutional]
batch_normalize=1
filters=256
size=3
stride=2
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear


[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

# Downsample

[convolutional]
batch_normalize=1
filters=512
size=3
stride=2
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear


[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear


[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear


[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear


[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear


[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

# Downsample

[convolutional]
batch_normalize=1
filters=1024
size=3
stride=2
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=1024
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=512
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=1024
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=512
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=1024
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

[convolutional]
batch_normalize=1
filters=512
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
filters=1024
size=3
stride=1
pad=1
activation=leaky

[shortcut]
from=-3
activation=linear

######################

[convolutional]
batch_normalize=1
filters=512
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=1024
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=1024
activation=leaky

[convolutional]
batch_normalize=1
filters=512
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=1024
activation=leaky

[convolutional]
size=1
stride=1
pad=1
filters=18
activation=linear


[yolo]
mask = 6,7,8
anchors = 10,13,  16,30,  33,23,  30,61,  62,45,  59,119,  116,90,  156,198,  373,326
classes=1
num=9
jitter=.3
ignore_thresh = .7
truth_thresh = 1
random=0


[route]
layers = -4

[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[upsample]
stride=2

[route]
layers = -1, 61



[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=512
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=512
activation=leaky

[convolutional]
batch_normalize=1
filters=256
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=512
activation=leaky

[convolutional]
size=1
stride=1
pad=1
filters=18
activation=linear


[yolo]
mask = 3,4,5
anchors = 10,13,  16,30,  33,23,  30,61,  62,45,  59,119,  116,90,  156,198,  373,326
classes=1
num=9
jitter=.3
ignore_thresh = .7
truth_thresh = 1
random=0



[route]
layers = -4

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[upsample]
stride=2

[route]
layers = -1, 36



[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=256
activation=leaky

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=256
activation=leaky

[convolutional]
batch_normalize=1
filters=128
size=1
stride=1
pad=1
activation=leaky

[convolutional]
batch_normalize=1
size=3
stride=1
pad=1
filters=256
activation=leaky

[convolutional]
size=1
stride=1
pad=1
filters=18
activation=linear


[yolo]
mask = 0,1,2
anchors = 10,13,  16,30,  33,23,  30,61,  62,45,  59,119,  116,90,  156,198,  373,326
classes=1
num=9
jitter=.3
ignore_thresh = .7
truth_thresh = 1
random=0
```

</details>

*   `obj.data`: 
Define parameters for class number, class name, path to training, testing, and backup directory

    ![](https://raw.githubusercontent.com/VuongTuanKhanh/Funix-Capstone-Project/main/images/obj_data.png)

You can use the following commands:

```
if not os.path.exists("./data/obj.data"):
    os.mkdir("./data/obj.data")

%%file ./data/obj.data

classes = 1
train = data/train.txt
valid = data/test.txt
names = data/obj.names
backup = backup/
```

*   `obj.names`: Define class names

    ![](https://raw.githubusercontent.com/VuongTuanKhanh/Funix-Capstone-Project/main/images/obj_names.png)

You can use the following commands:

```
if not os.path.exists("./data/obj.names"):
    os.mkdir("./data/obj.names")

%%file ./data/obj.names

Airborne_Object
```

Now, we need to download `pre-trained weights` for the `convolutional layers`.
This step downloads the `weights` for the `convolutional layers` of the `YOLOv3` network. By using these `weights` it helps your custom object detector to be way more accurate and not have to train as long. You don't have to use these weights but trust me it will help your modle converge and be accurate way faster. USE IT!

```Python
# upload pretrained convolutional layer weights
if not os.path.exists("darknet53.conv.74"):
    yolo_v3.wget_package("darknet53.conv.74", "http://pjreddie.com/media/files/darknet53.conv.74")
```

Refer to https://github.com/AlexeyAB/darknet for full instructions on setting up training on custom data. Minimally, you will have to do the following:

- Create file `yolo-obj.cfg` with the same content as in `yolov4-custom.cfg` (or copy `yolov4-custom.cfg` to `yolo-obj.cfg`) and:
  - change line batch to `batch=64`
  - change line subdivisions to `subdivisions=16`
  - change line max_batches to (`classes*2000`, but not less than number of training images and not less than `6000`), f.e. `max_batches=6000` if you train for 3 classes
  - change line steps to 80% and 90% of max_batches, f.e. `steps=4800,5400`
  - set network size `width=416` `height=416` or any value multiple of 32: https://github.com/AlexeyAB/darknet/blob/0039fd26786ab5f71d5af725fc18b3f521e7acfd/cfg/yolov3.cfg#L8-L9
  - change line `classes=80` to your number of objects(2) in each of 3 [yolo]layers:
https://github.com/AlexeyAB/darknet/blob/0039fd26786ab5f71d5af725fc18b3f521e7acfd/cfg/yolov3.cfg#L610
https://github.com/AlexeyAB/darknet/blob/0039fd26786ab5f71d5af725fc18b3f521e7acfd/cfg/yolov3.cfg#L696
https://github.com/AlexeyAB/darknet/blob/0039fd26786ab5f71d5af725fc18b3f521e7acfd/cfg/yolov3.cfg#L783
 - change [filters=255] to filters=(classes + 5)x3 in the 3 [convolutional] before each [yolo] layer. For 2 classes, change this to 21. Keep in mind that it only has to be the last [convolutional] before each of the [yolo] layers.
https://github.com/AlexeyAB/darknet/blob/0039fd26786ab5f71d5af725fc18b3f521e7acfd/cfg/yolov3.cfg#L603
https://github.com/AlexeyAB/darknet/blob/0039fd26786ab5f71d5af725fc18b3f521e7acfd/cfg/yolov3.cfg#L689
https://github.com/AlexeyAB/darknet/blob/0039fd26786ab5f71d5af725fc18b3f521e7acfd/cfg/yolov3.cfg#L776

- Create file obj.names in the directory `build\darknet\x64\data\`, with objects names - each in new line. The file content should look like-
```
Airplane
Helicopter
```

- Create file `obj.data` in the directory `build\darknet\x64\data\`, containing (where classes = number of objects):

```
classes = 2
train  = data/train.txt
valid  = data/test.txt
names = data/obj.names
backup = backup/
```
- Make sure (running the above cells already help you acheive this)
 - Image files of your objects are in the directory `build\darknet\x64\data\obj\`
 - Each image file has a corresponding label file with `.txt` extension containing `<object-class> <x_center> <y_center> <width> <height>`
 - Create files `train.txt` and `test.txt` containing images filenames of the images.

- Start training by using the command line: 
```
./darknet detector train data/obj.data yolo-obj.cfg yolov4.conv.137
```

# Train YOLOv3 with AOT dataset

And now, it is the time to **Train Our Custom Object Detector!**

**TIP**: 

<details>

`dont_show` flag stops a chart from popping up since cloud can't open images on the spot.

This training could take several hours depending on how many iterations you chose in the `.cfg` file. You will want to let this run as you sleep or go to work for the day, etc. However, **Colab Cloud Service** kicks you off it's VMs if you are idle for too long (30-90 mins).

To avoid this hold `(CTRL + SHIFT + i)` at the same time to open up the inspector view on your browser.

Paste the following code into your console window and hit **Enter**

```Javarscript
function ClickConnect(){
    console.log("Working"); 
    document.querySelector("colab-toolbar-button#connect").click() 
    }
setInterval(ClickConnect,60000)
```

Looks like this, it will click the screen every 10 minutes so that you don't get kicked off for being idle!

![](https://raw.githubusercontent.com/VuongTuanKhanh/Funix-Capstone-Project/main/images/javascript.png)

if you meet this error:
```
If /bin/bash: ./darknet: Permission denied
```

Then run this command to make `darknet` become executable

```
!chmod +x ./darknet
```

</details>

**TRICK**: If for some reason you get an error or your Colab goes idle during training, you have not lost your weights! Every 100 iterations a weights file called **yolov3_custom_last.weights** is saved to **mydrive/yolov3/backup/** folder (wherever your backup folder is). This is why we created this folder in our Google drive and not on the cloud VM. If your runtime crashes and your backup folder was in your cloud VM you would lose your weights and your training progress.

We can kick off training from our last saved weights file so that we don't have to restart! WOOHOO! Just run the following command but with your backup location.
```
!./darknet detector train data/obj.data cfg/yolov3.cfg /mydrive/yolov3/backup/yolov3_last.weights -dont_show
```