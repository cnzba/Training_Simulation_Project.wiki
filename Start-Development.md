# Employee Management Portal
## Front end technologies:
- Angular 7
- Angular material
   - Reactive forms   
## Back end technologies:
- .Net core 2.2
- Entity framework
## Project description:
- The purpose of this project is to train new joiners with the flow of the project.
- This application contains two modules:
   - Department
   - Employee
- CRUD(Create,Read,Update,Delete) operations for department have been completed.

## To be done:
- CRUD for employee.
- They can the refer code of department.

## Project structure

 [[/Images/Image1.PNG]]

## Table:
- Table for department is already available.
- You will have to create new table for employee using entity framework.
- Employee fields:
   - Id (PK)
   - First Name
   - Last Name
   - Email
   - Contact Number
   - Department(FK of Department table)

## Start Development:
-  Create table:
     - Create **Employee** model in Entity folder.

[[/Images/Image2.png]]

-   Add dbset in context class.

[[/Images/Image3.png]]

   - Open command line console(cmd) from **CBA Training** directory and run following command.
      ` dotnet ef migrations add employee` :
     
       - This will create one migration file.Then run following command
  
     `dotnet ef database update`
     - This command will create Employee table in your database.
## Controller and service:
- Create **EmployeeService** and **IEmployeeService** in service folder.
-  Register that service in Startup.cs file same as department.

[[/Images/Image4.png]]

   - Now write all methods in interface and implement those method in service class to perform CRUD operations.
- You can refer Department service.
- Once you are done with service , now create EmployeeControllers in Controllers folder.
- Implement all API to perform CRUD operations. You can take reference of DepartmentController.

## Create angular component,service and UI.
-  Open Command prompt from ClientApp folder to create component.

    `ng generate component Employee`
- It will create component and html file for angular.
- Now go to the **CBA Training\ClientApp\src\app\employee** and run following command from cmd
`ng generate service Employee`
- Now check **employee** folder at **ClientApp\src\app**. All angular files must have been generated.
- While running above command if you are getting following error.
`More than one module matches. Use skip-import option to skip importing the component into the closest module.`
- Then run following command
`ng generate component Employee skip-import`
- If still you are getting error then run following command.
 `ng generate service Employee --module app`
- Now check app.module.ts file. Employee component must be imported.
there.

[[/Images/Image5.png]]
- Same way you can generate component for add-update employee. 
- Register route for employee. 
 https://angular.io/start/start-routing

[[/Images/Image6.png]]
- Add route to home.component.html.

[[/Images/Image7.png]]
- Now implement functionality for client side. You can refer department module for implementations.
- For ng-materail refer following link:
https://v7.material.angular.io/components/input/overview
- You can create model on client side by manually creating typescript.