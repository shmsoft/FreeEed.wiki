# FreeEed can detect PII using Inabia or Amazon. 

**Example**

_Input_

Hello 713-777-7777 Name: John Doe, johndoe@gmail.com. Lorem Ipsum is simply dummy text of the printing and typesetting industry. 1301 McKinney St #2400, Houston, TX 77010

_Output_

Phone: 713-777-7777  
Name: John Doe  
Email: johndoe@gmail.com  
Address: 1301 McKinney St #2400, Houston, TX 77010  

**How to tell FreeEed to do this for you?**

The PII settings are in the AI Advisor tab of the project setup.

![inabia](https://user-images.githubusercontent.com/603769/158876658-00e928e0-c94d-4489-a2f7-7672a8bb36ad.png)


So, first, you need to choose whether you want PII analysis or not and do you want to detect PII using Inabia or Amazon. You will need to set up the number of documents you wish to analyze per project. That is because this service is slow. Amazon takes 30 minutes to analyze 2,000 documents. Inabia time is similar.

For the Inabia service, you would need Inabia to give you a token. I (mark@scaia.ai) can ask them to provide you with a token if you want.

For Amazon, you will need an Amazon account, two keys that Amazon will give you, and a payment method. Amazon charges you directly using your account, and I am not putting anything on top of your payments to them. The prices are, in my opinion, very low. Here they are https://aws.amazon.com/comprehend/pricing/. Some very rough estimates, with **no promises of precision**. 10,000 characters per document are 100 units. Each unit is .01 cents. Thus, each document is 1 cent for PII analysis, payable to Amazon.


