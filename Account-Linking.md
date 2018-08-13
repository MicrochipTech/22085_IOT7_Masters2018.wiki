Account linking is a required step for enabling voice control using Both Google assistant as well as Amazon Alexa. Follow the steps below to setup an Amazon Cognito OAuth setup. 

* Go to [AWS Console](https://console.aws.amazon.com), create an account and Login.
* Search and go to Cognito service.

 ![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/010-CognitoSearch.png)

* Click on `Manage your User Pools` , Create a User Pool, Enter your pool name
* Click on `Step through settings`

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/011-CreateUserPool.png)

* Check Email address or phone number and check `Allow email addresses`. Also check the email as attribute.

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/012-UserPoolSettings1.png)

* Select password strength parameters. 

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/013-UserPoolSettings2.png)

* In the next page , leave the default options in subsequent screens and create the pool

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/014-UserPoolSettings3.png)

***

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/015-UserPoolSettings4.png)

***

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/016-UserPoolSettings5.png)

***

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/017-UserPoolSettings6.png)

***

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/018-UserPoolSettings7.png)

***

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/019-UserPoolSettings8.png)

***

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/020-UserPoolSettings9.png)

***

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/021-UserPoolSettings10.png)

* Create a Domain Name from the App Integration menu and give your own domain prefix. Make a note of this domain

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/022-UserPoolSettings11.png)

* From General settings, click on App Clients > Add an App client

* Add your own App client name for Google and click on Create app client. We will repeat this for Amazon as well.

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/023-UserPoolSettings12.png)

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/024-UserPoolSettings13.png)

* Now we have two app clients created. Take note of the client IDs.

![](https://github.com/MicrochipTech/22085_IOT7_Masters2018/raw/master/Docs/WikiImages/025-UserPoolSettings14.png)