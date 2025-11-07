
In the following steps, we demonstrate how to generate a customized Xyna Factory running in a Docker container. To do that we use the Python script createProjectBaseImage.py which is available for free on Github.

## Prerequisites
The script requires a command line environment where Docker and Python are installed. Internet access is needed.


## Step 1: Download the Script
Select a local folder, open a Unix shell there, and execute the following command to download the script:
```bash
curl https://raw.githubusercontent.com/Xyna-Factory/xyna-images/refs/heads/main/projectimagetools/createProjectBaseImage.py -o createProjectBaseImage.py
```
(The script can also be viewed by web browser https://github.com/Xyna-Factory/xyna-images/blob/main/projectimagetools/createProjectBaseImage.py)

## Step 2: Choose Xyna Base Image
Choose a Xyna Factory Docker image on which your new customized image will be based. If an image with that name is not already present in your local Docker environment, the script will later download it from Dockerhub. Xyna Factory images on Dockerhub can be found here: https://hub.docker.com/u/xynafactory.
In the following examples, we will use the image **xynafactory/xynabase:latest**.

## Step 3: Generate a default property file
In the local folder where you downloaded the script, execute the following command:
```bash
python3 createProjectBaseImage.py createPropertiesFile -input "<image-name>" -output "<property-file-name>"
```
The parameter **image-name** is the one you chose in step 2. Parameter **property-file-name** is the name of the default property file the script creates.
Example:
```bash
python3 createProjectBaseImage.py createPropertiesFile -input "xynafactory/xynabase:latest" -output "my.project.1.properties"
```

## Step 4: Edit the property file
Now you can edit the property file. All available Xyna applications are listed in the format
```text
APP_<name>=FALSE  # <file-path>
```
For each Xyna application you want installed on your customized Xyna Factory, just replace FALSE with TRUE, and save your changes.

## Step 5: Generate the Dockerfile
Now you start the script again with different parameters:
```bash
python3 createProjectBaseImage.py createDockerfile -input "<property-file-name>" -output "<Dockerfile>"
```
Parameter **property-file-name** is your edited property file from step 4. Parameter **Dockerfile** is the name of the Dockerfile the script will create, usually just "Dockerfile". (If you use another name, you have to keep that in mind and adjust the Docker command in step 6, which assumes you chose "Dockerfile".)
Example:
```bash
python3 createProjectBaseImage.py createDockerfile -input "my.project.1.properties" -output "Dockerfile"
```

## Step 6: Build the Docker image
With the Dockerfile generated in step 5, you can now create a new Docker image that is based on the image you chose in step 2 and contains your new customized Xyna Factory.
In the folder with the generated Dockerfile, execute:
```bash
docker build -t "<new-image-name>" .
```
Example:
```bash
docker build -t "my.project.1.image.xyna" .
```

## Step 7: Start the Docker container
Execute:
```bash
docker run -d -t --name "<new-container-name>" "<new-image-name>"
```
Example:
```bash
docker run -d -t --name "my.project.1.container.xyna" "my.project.1.image.xyna"
```