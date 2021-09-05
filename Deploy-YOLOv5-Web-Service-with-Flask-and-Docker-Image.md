*📚 This guide explains the details of the YOLOv5 Deployment with Flase 🚀. UPDATED 04 September 2021.*

# Objective
The purpose of this tutorial is to show how to deploy a web service for **YOLOv5** using your own weights generated after training a **YOLOv5** model on your dataset.

In order to do this, you will use **Flask**, an open-source micro framework for web development in Python. You will also learn how to build and use a custom **Docker image** for a **Flask** application.

# Requirements
* Docker installed on your local computer
* Some knowledge about building image and `Dockerfile`
* Your weights obtained from training a **YOLOv5** model on your dataset 

# Instructions
You have to create the folder named `models_train` and this is where you can store the weights generated after your trainings. You are free to put as many weight files as you want in the `models_train` folder.

Here we will mainly discuss how to write the `app.py` code, the requirements.txt file and the `Dockerfile`.

## Write the Flask application

Create a Python file named `app.py`. Inside that file, import your required modules:

```python
import io
from PIL import Image
import cv2
import torch
from flask import Flask, render_template, request, make_response
from werkzeug.exceptions import BadRequest
import os
```

Create **Flask** app:
```python
app = Flask(__name__)
```

Load your own weights. Here a python dictionary is created to store the name of each of your weight files (key) and the corresponding model (value).
```python
# create a python dictionary for your models d = {<key>: <value>, <key>: <value>, ..., <key>: <value>}
dictOfModels = {}
# create a list of keys to use them in the select part of the html code
listOfKeys = []
for r, d, f in os.walk("models_train"):
    for file in f:
        if ".pt" in file:
            # example: file = "model1.pt"
            # the path of each model: os.path.join(r, file)
            dictOfModels[os.path.splitext(file)[0]] = torch.hub.load('ultralytics/yolov5', 'custom', path=os.path.join(r, file), force_reload=True)
            # you would obtain: dictOfModels = {"model1" : model1 , etc}
    for key in dictOfModels :
        listOfKeys.append(key)     # put all the keys in the listOfKeys
    print(listOfKeys)
```

Write the inference function:
```python
def get_prediction(img_bytes,model):
    img = Image.open(io.BytesIO(img_bytes))
    # inference
    results = model(img, size=640)  
    return results
```
Define the GET method:
```python
@app.route('/', methods=['GET'])
def get():
    # in the select we will have each key of the list in option
    return render_template("index.html", len = len(listOfKeys), listOfKeys = listOfKeys)
```

Define the POST method:
```python
@app.route('/', methods=['POST'])
def predict():
    file = extract_img(request)
    img_bytes = file.read()
    # choice of the model
    results = get_prediction(img_bytes,dictOfModels[request.form.get("model_choice")])
    print(f'User selected model : {request.form.get("model_choice")}')
    # updates results.imgs with boxes and labels
    results.render()
    # encoding the resulting image and return it
    for img in results.imgs:
        RGB_img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
        im_arr = cv2.imencode('.jpg', RGB_img)[1]
        response = make_response(im_arr.tobytes())
        response.headers['Content-Type'] = 'image/jpeg'
    # return your image with boxes and labels
    return response

def extract_img(request):
    # checking if image uploaded is valid
    if 'file' not in request.files:
        raise BadRequest("Missing file parameter!")
    file = request.files['file']
    if file.filename == '':
        raise BadRequest("Given file is invalid")
    return file
```

Start your app:
```python
if __name__ == '__main__':
    app.run(debug=True,host='0.0.0.0')
```

## Write the requirements.txt file for the application
The `requirements.txt` file will allow us to write all the modules needed to make our application work. This file will be useful when writing the `Dockerfile`.

```
Flask==1.1.2
pandas
opencv-python-headless
matplotlib
seaborn
```

## Write the Dockerfile for the application
Your `Dockerfile `should start with the the `FROM `instruction indicating the parent image to use. In our case we choose to start from a pytorch image:
```
FROM pytorch/pytorch
```

Create the home directory and add your files to it:
```
WORKDIR /workspace
ADD . /workspace
```

Install the requirements.txt file which contains your needed Python modules using a pip install ... command:
```
RUN pip install -r requirements.txt
```

Define your default launching command to start the application:
```
CMD [ "python" , "/workspace/app.py" ]
```

## Build the Docker image from the Dockerfile
Launch the following command from the `Dockerfile `directory to build your application image:
```
docker build . -t yolov5_web:latest
```
- The dot `.` argument indicates that your build context (place of the `Dockerfile `and other needed files) is the current directory.
- The `-t` argument allows you to choose the identifier to give to your image. Usually image identifiers are composed of a name and a version `tag <name>:<version>`. For this example we chose `yolov5_web:latest`.

## Test it locally (optional)
Launch the following Docker command to launch your application locally on your computer:
```
docker run --rm -it -p 5000:5000 --user=42420:42420 yolov5_web:latest
```

# Docker and Docker Hub
**Docker Hub** repositories allow you share container images with your team, customers, or the Docker community at large.

**Docker images** are pushed to Docker Hub through the `docker push` command. A single **Docker Hub** repository can hold many Docker images (stored as tags).

## Creating repositories
To create a repository, sign into **Docker Hub**, click on **Repositories **then **Create Repository**:
![](https://docs.docker.com/docker-hub/images/repos-create.png)

When creating a new repository:
- You can choose to put it in your Docker ID namespace, or in any organization where you are an owner.
- The repository name needs to be unique in that namespace, can be two to 255 characters, and can only contain lowercase letters, numbers, hyphens (`-`), and underscores (`_`).
- The description can be up to 100 characters and is used in the search result.
- You can link a GitHub or Bitbucket account now, or choose to do it later in the repository settings.
![](https://docs.docker.com/docker-hub/images/repo-create-details.png)

After you hit the **Create** button, you can start using `docker push` to push images to this repository.

## Pushing a Docker container image to Docker Hub
To push an image to **Docker Hub**, you must first name your local image using your **Docker Hub** username and the repository name that you created through Docker Hub on the web.

You can add multiple images to a repository by adding a specific `:<tag>` to them (for example `docs/base:testing`). If it’s not specified, the tag defaults to latest.

Name your local images using one of these methods:
- When you build them, using `docker build -t <hub-user>/<repo-name>[:<tag>]`
- By re-tagging an existing local image `docker tag <existing-image> <hub-user>/<repo-name>[:<tag>]`
- By using `docker commit <existing-container> <hub-user>/<repo-name>[:<tag>]` to commit changes
Now you can push this repository to the registry designated by its name or tag.
```
docker push <hub-user>/<repo-name>:<tag>
```
The image is then uploaded and available for use by your teammates and/or the community.