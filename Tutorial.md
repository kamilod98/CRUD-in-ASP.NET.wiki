Before starting, all the code that will be shown will be available in the repository files.

# **Creation of the project**
The first thing to do is go to File> New> Project.

![Captura 1](https://user-images.githubusercontent.com/48096206/58907034-e41ef900-86d2-11e9-8826-e8bfc21ec2bd.png)

Once the previous step is done, we will select the option ASP.NET Web Application (.NET Framework) and click on Accept.

![Captura 2](https://user-images.githubusercontent.com/48096206/58913543-079d7000-86e2-11e9-96df-43f41dd0c295.png)

Next, we select the MVC option and accept to complete the creation of the project.

![Captura 3](https://user-images.githubusercontent.com/48096206/58913621-387da500-86e2-11e9-93ba-f62d120a9e87.png)

Once the project has been created, different folders have been created to work with the MVC model, which are: Views, Controllers and Models

![Captura 4](https://user-images.githubusercontent.com/48096206/58913664-4af7de80-86e2-11e9-8139-576c9ce7dd11.png)

# **Creation of models**
As we are going to work with the MVC model, we must first create the model, for this example an application will be created that allows to make a CRUD of users.

To create a model we will do the following:
1. Right click on the Models folder and select the option Add and then Class, name the class and accept. As a tip, it is good to place the file type, if it is a model, controller or view, for example UsersModel.

![Captura 5](https://user-images.githubusercontent.com/48096206/58915377-7ed50300-86e6-11e9-9aa3-38d4ef090f42.png)

2. In this model we will create the variables and methods of Show, Create, Edit and Delete. In addition, we will use different methods to validate the fields when registering or editing the information. Also, in the methods there are calls to Dao type files which will be created later.

![Captura 6](https://user-images.githubusercontent.com/48096206/58915395-8dbbb580-86e6-11e9-8de3-b48bcb303496.png)
![Captura 7](https://user-images.githubusercontent.com/48096206/58915438-a1671c00-86e6-11e9-9783-e19e1a69f448.png)







