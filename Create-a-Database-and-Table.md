Create the database _DbCompanyLtd_ and the table _tbCustomer_ to store all the records of customers. Open SQL Server and use the following script:

> CREATE DATABASE DbCompanyLtd   
> GO   
>
> USE [DbCompanyLtd]   
> GO   
>
> CREATE TABLE [dbo].[tbCustomer](    
>     [CustomerId] INT IDENTITY(1,1) NOT NULL,    
>     [FirstName] VARCHAR(20) NOT NULL,    
>     [LastName] VARCHAR(20) NOT NULL,   
>     [Address] VARCHAR(50) NULL,    
>     [Email] VARCHAR(20) NULL,    
>     [ContactNo] INT NULL,    
>     [IsActive] BIT NOT NULL DEFAULT 1    
>     )