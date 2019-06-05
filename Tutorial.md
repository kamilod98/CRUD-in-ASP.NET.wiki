Before starting, all the code that will be shown will be available in the repository files.

# **Creation of the project**
1. The first thing to do is go to File> New> Project.

![Captura 1](https://user-images.githubusercontent.com/48096206/58907034-e41ef900-86d2-11e9-8826-e8bfc21ec2bd.png)

2. Once the previous step is done, we will select the option ASP.NET Web Application (.NET Framework) and click on Accept.

![Captura 2](https://user-images.githubusercontent.com/48096206/58913543-079d7000-86e2-11e9-96df-43f41dd0c295.png)

3. Next, we select the MVC option and accept to complete the creation of the project.

![Captura 3](https://user-images.githubusercontent.com/48096206/58913621-387da500-86e2-11e9-93ba-f62d120a9e87.png)

4. Once the project has been created, different folders have been created to work with the MVC model, which are: Views, Controllers and Models

![Captura 4](https://user-images.githubusercontent.com/48096206/58913664-4af7de80-86e2-11e9-8139-576c9ce7dd11.png)

# **Creation of models**
As we are going to work with the MVC model, we must first create the model, for this example an application will be created that allows to make a CRUD of users.

To create a model we will do the following:
1. Right click on the Models folder and select the option Add and then Class, name the class and accept. As a tip, it is good to place the file type, if it is a model, controller or view, for example UsersModel.

![Captura 5](https://user-images.githubusercontent.com/48096206/58915377-7ed50300-86e6-11e9-9aa3-38d4ef090f42.png)

2. In this model we will create the variables and methods of Show, Create, Edit and Delete. In addition, we will use different methods to validate the fields when registering or editing the information. Also, in the methods there are calls to Dao type files which will be created later.

![Captura 6](https://user-images.githubusercontent.com/48096206/58915395-8dbbb580-86e6-11e9-8de3-b48bcb303496.png)
![Captura 7](https://user-images.githubusercontent.com/48096206/58915438-a1671c00-86e6-11e9-9783-e19e1a69f448.png)

# **Creating a Controller**
To create a Controller, the following must be done:

1. Select the Controllers folder and right click, select Add and then Controller.

![Captura 8](https://user-images.githubusercontent.com/48096206/58918232-1179a000-86ef-11e9-82c7-734e9ac5cfbf.png)

2. Now we select the MVC Controller option: blank, we accept and place the name of the Controller.

![Captura 9](https://user-images.githubusercontent.com/48096206/58918249-26eeca00-86ef-11e9-8f11-054d6bf33b77.png)

3. In this file we will place the necessary Actions to make the communication between the Model and the View.

![Captura 10](https://user-images.githubusercontent.com/48096206/58918483-0a06c680-86f0-11e9-8f94-c4cf968a23be.png)
![Captura 11](https://user-images.githubusercontent.com/48096206/58918539-3fabaf80-86f0-11e9-8b0f-91d1e8faba9d.png)
![Captura 12](https://user-images.githubusercontent.com/48096206/58918561-50f4bc00-86f0-11e9-938b-07b874c241e7.png)
![Captura 13](https://user-images.githubusercontent.com/48096206/58918583-67027c80-86f0-11e9-9351-51891973c3e0.png)

# **Creating a View**
A view in ASP.NET is a file that is written in HTML language and has some characteristics of Razor, therefore, for this example there are several Views, which allow us to generate forms or tables to show or obtain information. For this reason, the steps to create a view are:

1. There are two ways to create a view, the normal way, which is to right click on the Views folder then on Add and finally on Vista. On the other hand, create it by means of the name of the Action that is in the controller, we right click on the name of the Action and Add View.

![Captura 14](https://user-images.githubusercontent.com/48096206/58919944-a4b5d400-86f5-11e9-96c7-92a9b1a68b45.png)
![Captura 15](https://user-images.githubusercontent.com/48096206/58919953-b0a19600-86f5-11e9-8df2-f3313e08aeb2.png)

2. View to show the information of the Users registered in the Database.

![Captura 16](https://user-images.githubusercontent.com/48096206/58919964-beefb200-86f5-11e9-9e77-ed3dc9d52eb3.png)

3. View to show the registration form.

![Captura 17](https://user-images.githubusercontent.com/48096206/58919989-cfa02800-86f5-11e9-839d-012580affac8.png)
![Captura 18](https://user-images.githubusercontent.com/48096206/58920006-da5abd00-86f5-11e9-9a63-5edb80c69191.png)

4. View to generate the modification form.

![Captura 19](https://user-images.githubusercontent.com/48096206/58920022-e6df1580-86f5-11e9-9782-ce2823a0a039.png)
![Captura 20](https://user-images.githubusercontent.com/48096206/58920035-f3fc0480-86f5-11e9-85b6-6b3ab63fb1f9.png)

5. View to generate a confirmation that the user's registration was successful

![Captura 21](https://user-images.githubusercontent.com/48096206/58920050-01b18a00-86f6-11e9-9fe1-03fa35fd952d.png)

6. View to generate a confirmation when deleting a user.

![Captura 22](https://user-images.githubusercontent.com/48096206/58920058-0bd38880-86f6-11e9-919b-c4b039d8f09c.png)

# **Creation of the database**
It is important to have a connection to a database that allows us to save, display and modify the information when necessary. Therefore, we will create the database using the tool provided by ASP.NET, as we will see below.

1. As a first step we must open the SQL Server object explorer. To create the database.






