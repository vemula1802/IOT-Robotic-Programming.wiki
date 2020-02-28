# Node Red

### Pre-requisites
* Need to download and install Node js.
* Node red package has to installed using node package manager with command "npm install -g --unsafe-perm node-red".
* For enabling the twitter node we need to install a node package using command "npm install node-red-node-twitter".
* To post a tweet in Twitter using node-red we need to have a twitter developer account. After creating the developer account we need to create a app and Api keys and session keys has to be given in Twitter node to get the access to your twitter account.
* For getting the email node in node red we need to install a npm package using command "npm install node-red-node-email".
* To send a email we need to give the credentials in email node and also enable the less secure app in gmail account inorder to allow the email from a less secure app.
* Need to signup in openWeather site to get the Api Key which is needed to get the weather details from the openweather api.

[Video Link](https://www.youtube.com/watch?v=sleOAiV9Cis&feature=youtu.be)

### Flow
* After deploying the created flow we need to trigger the flow then a http request will make a http request to openweather and get the weather details and send it to the function as a input.
* In the function by using the payload from the http request we are forming the statement to send as a email and to post a tweet.
Screenshots


### Github Links:
• Rajashekar Reddy Vemula https://github.com/vemula1802/IOT-Robotic-Programming

• Karishma Yallanki https://github.com/karishma78/Iot-robotic-programming

• Keesari Shravyala https://github.com/Shravyala/IOT-Robotic-Programming

• Sarath Krishna https://github.com/sm3mb/IOT