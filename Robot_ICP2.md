INTRODUCTION:

In this assignment we are going to do the Audio classification with Machine Learning. Where the code is provided a input of audio file and output can predict the classification of that file like Dog barking, Baby crying, Gun shoot etc.

PACKAGES NEEDED:

* Python
* Librosa
* Keras
* Tensor Flow
* Matplotlib
 
IDE : Pycharm

Youtube Link : https://youtu.be/qMLLcY90phE

IMPLEMENTATION:

* First step is to install the Python. Make sure you install all the required packages like Librosa, Keras, Tensor Flow. 
These are the main packages we are making use in this implementation of Audio classification.

* With the help of PIP we can install the required packages. With the installation of Python it will install the PIP automatically. Check the version of the PIP and update if it is less than 19.

* It is recommended to create a virtual environment in python to avoid the package conflicts. To create the virtual environment in windows command is "py -m venv env". After creating the environment we need to active that using ".\env\Scripts\activate".

* Install Tensorflow before that check weather you meet all the system requirements to install the TensorFlow.

* It can be installed using PIP by executing the command "pip install --upgrade tensorflow".

* After installing the required packages using pip. We write the script using IDE Pycharm.

* In order to do audio classification we need a model to which is already trained or we can make our own model and train that model by providing the data.

* To train the model on our own it required a lot of data so we make use of the pre trained model developed by UrbanSound. It is provided the dataset to test the model.

* By reading the Audio file and passing it to the predicted_vector method and comparing the inverse transform with the predicted class in the model.

* We can get the prediction of all the classes but the maximum is given to the most matched class in the model and we are generating the waveplot for the uploaded audio file.

* We are calculating the execution time of the program by using the "time" package.


OUTPUT IMAGES:

* The below is the output for the drilling audio file. It is giving 96% for drilling class.

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Robot_ICP2/Documentation/Screenshots/drilloutput.PNG)

* The below is the wave plot for the drilling audio file.

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Robot_ICP2/Documentation/Screenshots/drillplot.PNG)

* The below is the output for the Siren audio file. It is giving 99% for Siren class.

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Robot_ICP2/Documentation/Screenshots/sirenoutput.PNG)

* The below is the wave plot for the Siren audio file.

![](https://github.com/vemula1802/IOT-Robotic-Programming/blob/master/Robot_ICP2/Documentation/Screenshots/sirenplot.PNG)

CONCLUSION:

In this module we learned how to make use of the pre-trained models for audio classification and the provide with the additional new classes to the trained model to make the model detect the lung sounds.

Team members: Github Links

Karishma yallanki https://github.com/karishma78/Iot-robotic-programming

Rajashekar Vemula https://github.com/vemula1802/IOT-Robotic-Programming

Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming

sarath krishna https://github.com/sm3mb/IOT