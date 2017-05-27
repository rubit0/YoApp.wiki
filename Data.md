# Data

This is the data repository for the backend projects.  
Powered by Entity Framework Core, this repository follows the Code First approach, so all Migrations can be found here.

## Repositories

To bound the context of each domain to a specific data set, this project offers several [repositories](https://github.com/rubit0/YoApp/tree/master/src/Infrastructure/YoApp.Data/Repositories).  
From there, you add the needed repositories as private fields to an object which inherits from [UnityOfWorkBase](https://github.com/rubit0/YoApp/blob/master/src/Infrastructure/YoApp.Data/UnitOfWorkBase.cs) for easy consumption.

## Executable

Due to limitations with the Entity Framework Core tooling, this project is forced to be a console application.  
This is why you can find a [Program](https://github.com/rubit0/YoApp/blob/master/src/Infrastructure/YoApp.Data/Misc/Program.cs) class in the Misc folder which can be safely ignored.