**Introduction**

This is an MVC Web Application based on ASP.NET and C# to perform CRUD (Create, Read, Update and Delete) operations for a sample Customer Record Management System.

**Prerequisites**
* .NET Framework 4.7.2
* Visual Studio 2015
* SQL Server 2016

**Create a Database and Table**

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

**Create MVC Web Application**

Open Visual Studio and select File > New > Project

1. The New Project dialog will open then expand Installed > Templates > Visual C# > Web. Select ASP.NET Web Application.
   * **Name:** WebCRUD
   * **Location:** D:\SampleProjects\prjCRUD
   * **Solution Name:** slnCRUD

2. Click OK to continue. The dialog New ASP.NET Project will open. Select MVC and set to no Authentication.

3. Proceed with creation.

4. Now the project has been created and you may observe the folders Models, Views and Controllers from Solution Explorer.

5. First, delete the folder Home inside folder View and _HomeController.cs_ inside folder Controllers. Remove all the Home related links from _Views > Shared > _Layout.cshtml_.

**Add Controller**
1. Right-click on the Controllers folder and select _Add > Controller_, the dialog Add Scaffold will open. On the left, expand Installed then select Controller. In the middle content, select MVC 5 Controller – Empty then proceed with Add.

2. The dialog Add Controller will appear and set the Controller name as CustomerController then hit Add.

3. Now you may observe the _CustomerController.cs_ and by default, a folder Customer will be created inside Views folder.

**Add Model**
1. Right-click on the Models folder and select _Add > Class_. Set the Name as _Customer.cs_ then proceed with Add. This class will contain our Customer model properties.

2. Add one more class to Model Folder and called it as _CustomerDataAccessLayer.cs_ which contains our database related operations.

3. Open _Customer.cs_ and put the following code in it. Since we are adding the required validators to the fields of Customer class, identify the _System.ComponentModel.DataAnnotations_ library.

> using System.ComponentModel.DataAnnotations;
>
> namespace WebCRUD.Models
> {
>
>     public class Customer
>     {
>
>         [Key]
>         public int CustomerId { get; set; }
>
>         [Required(ErrorMessage = "First Name is required.")]
>         [Display(Name ="First Name")]
>         public string FirstName { get; set; }
>
>         [Required(ErrorMessage = "Last Name is required.")]
>         [Display(Name = "Last Name")]
>         public string LastName { get; set; }
>
>         [Display(Name = "Address")]
>         public string Address { get; set; }
>
>         [Display(Name = "Email Adress")]
>         public string Email { get; set; }
>
>         [Display(Name = "Contact No.")]
>         public string ContactNo { get; set; }
>
>         [Display(Name = "Is Active")]
>         public bool IsActive { get; set; }
>         /// <summary>
>         /// Concatenate first name and last name then return as full name
>         /// </summary>
>         [Display(Name = "Full Name")]
>         public string FullName {
>             get {
>                 if (string.IsNullOrEmpty(FirstName))
>                     return null;
>                 else
>                     return FirstName + " " + LastName;               
>             }
>         }
>     }
> }

4. Before add code for Data Access Layer, set your connection string accordingly on the Web.Config. For example:

`<connectionStrings>`   
`<add name="DBCS" connectionString="Data Source=(local);Initial Catalog=DbCompanyLtd;Integrated Security=false;uid=dbuser;password=pass;" providerName="System.Data.SqlClient" />`   
`</connectionStrings>`

5. Now, open CustomerDataAccessLayer.cs and put the following code to handle database operations.

> using System;   
> using System.Collections.Generic;   
> using System.Configuration;   
> using System.Data.SqlClient;   
>
> namespace WebCRUD.Models
> {
>
>     public class CustomerDataAccessLayer
>     {
>
>         /// Set the database connection
>         public SqlConnection objConnection()
>         {
>             SqlConnection objCon = new SqlConnection();
>             objCon = new SqlConnection(ConfigurationManager.ConnectionStrings["DBCS"].ConnectionString);
>             return objCon;
>         }
>
>         /// Get all customers from the table tbCustomer
>         public IEnumerable<Customer> GetAllCustomers()
>         {
>             string strSql = string.Empty;
>             List<Customer> lstCust = new List<Customer>();
>             strSql = "SELECT * FROM [dbo].[tbCustomer]";
>             using (SqlConnection objCon = objConnection())
>             {                
>                 SqlCommand objCmd = new SqlCommand(strSql, objCon);
>                     //name of connection assigned from the Web.Config
>                     objCon.Open();
>                     SqlDataReader objReader = objCmd.ExecuteReader();
>                     while (objReader.Read())
>                     {
>                         Customer objCust = new Customer();
>                         objCust.CustomerId = Convert.ToInt32(objReader["CustomerId"]);
>                         objCust.FirstName = objReader["FirstName"].ToString();
>                         objCust.LastName = objReader["LastName"].ToString();
>                         objCust.Address = objReader["Address"].ToString();
>                         objCust.Email = objReader["Email"].ToString();
>                         objCust.ContactNo = objReader["ContactNo"].ToString();
>                         objCust.IsActive = Convert.ToBoolean(objReader["IsActive"]);
>                         lstCust.Add(objCust);
>                     }
>             }
>             return lstCust;
>         }
>
>         /// Query Customer by CustomerId
>         public Customer GetCustomerById(int? CustomerId)
>         {
>             string strSql = string.Empty;
>             Customer objCust = new Customer();
>             strSql = "SELECT * FROM [dbo].[tbCustomer] WHERE [CustomerId] = " + CustomerId;
>             using (SqlConnection objCon = objConnection())
>             {
>                 SqlCommand objCmd = new SqlCommand(strSql, objCon);
>                 objCon.Open();
>                 SqlDataReader objReader = objCmd.ExecuteReader();
>                 while (objReader.Read())
>                 {
>                     objCust.CustomerId = Convert.ToInt32(objReader["CustomerId"]);
>                     objCust.FirstName = objReader["FirstName"].ToString();
>                     objCust.LastName = objReader["LastName"].ToString();
>                     objCust.Address = objReader["Address"].ToString();
>                     objCust.Email = objReader["Email"].ToString();
>                     objCust.ContactNo = objReader["ContactNo"].ToString();
>                     objCust.IsActive = Convert.ToBoolean(objReader["IsActive"]);
>                 }
>             }
>             return objCust;
>         }
>
>         /// Create a new customer
>         public void CreateCustomer(Customer cust)
>         {
>             string strSql = string.Empty;
>             strSql = "INSERT INTO [dbo].[tbCustomer] " +
>                         "([FirstName], [LastName], [Address], [Email], [ContactNo])" +
>                         " VALUES " +
>                         "('" + cust.FirstName + "', '" + cust.LastName + "', '" + cust.Address + "', '" + cust.Email + "', " + cust.ContactNo + ")";
>             using (SqlConnection objCon = objConnection())
>             {
>                 SqlCommand cmd = new SqlCommand(strSql, objCon);
>                 objCon.Open();
>                 cmd.ExecuteNonQuery();
>                 objCon.Close();
>             }
>         }
>
>         /// Update Customer by the CustomerId
>         public void UpdateCustomerById(Customer cust)
>         {
>             string strSql = string.Empty;
>             strSql = "UPDATE [dbo].[tbCustomer] " +
>                         "SET [FirstName] = '" + cust.FirstName + 
>                         "', [LastName] =' " + cust.LastName +
>                         "', [Address] = '" + cust.Address +
>                         "', [Email] = '" + cust.Email +
>                         "', [ContactNo] = " + cust.ContactNo +
>                         " WHERE [CustomerId] = " + cust.CustomerId;                        
>             using (SqlConnection objCon = objConnection())
>             {
>                 SqlCommand cmd = new SqlCommand(strSql, objCon);
>                 objCon.Open();
>                 cmd.ExecuteNonQuery();
>                 objCon.Close();
>             }
>         }
>
>         /// Delete a customer by CustomerId
>         public void DeleteCustomerById(int CustomerId)
>         {
>             string strSql = string.Empty;
>             strSql = "DELETE [dbo].[tbCustomer] WHERE [CustomerId] = " + CustomerId;
>             using (SqlConnection objCon = objConnection())
>             {
>                 SqlCommand cmd = new SqlCommand(strSql, objCon);
>                 objCon.Open();
>                 cmd.ExecuteNonQuery();
>                 objCon.Close();
>             }
>         }
>     }
> }


**Add Views**

* **Read**

1. To add View, open the file _CustomerController.cs_ 

`public ActionResult Index()`   
`{`   
      `return View();`   
`}`   

2. On the code, right-click on _View()_ from action method _Index()_ then select Add View. From the dialog, Add View, by default the View name is set as Index, do not change the name. Check and use the default Layout page then proceed with Add.

3. Index view is used to read all customer records present in the database. Additionally, we will also provide action methods Create, Update and Delete on each record.

4. Open the _Views > Customer > Index.cshtml_ and put the following code in it.

`@{`   
`    ViewBag.Title = "Customer";`   
`    Layout = "~/Views/Shared/_Layout.cshtml";`   
`}`   
`@model IEnumerable<WebCRUD.Models.Customer>`   
`<div class="jumbotron">`   
`    <h2>CRUD Operation</h2>`   
`    <p class="lead">This is an MVC web application performing CRUD (Create, Read, Update and Delete) operation with a sample Customer Record Management System.</p>`   
`</div>`   
`<p>`   
    `@Html.ActionLink("Create", "CreateUpdate", null, new { @class = "btn btn-primary" })`   
`</p>`   
`<table class="table">`   
    `<thead>`   
        `<tr>`   
            `<th>`   
                `<b>@Html.DisplayNameFor(model => model.FullName)</b>`   
            `</th>`   
            `<th>`   
                `<b>@Html.DisplayNameFor(model => model.Address)</b>`  
            `</th>`   
            `<th>`   
                `<b>@Html.DisplayNameFor(model => model.Email)</b>`   
            `</th>`   
            `<th>`   
                `<b>@Html.DisplayNameFor(model => model.ContactNo)</b>`   
            `</th>`   
            `<th>`   
                `<b>@Html.DisplayNameFor(model => model.IsActive)</b>`   
            `</th>`   
            `<th></th>`   
            `<th></th>`   
        `</tr>`   
    `</thead>`   
    `<tbody>`   
        `@foreach (var item in Model)`   
        `{`   
            `<tr>`   
                `<td>`   
                    `@Html.DisplayFor(modelItem => item.FullName)`   
                `</td>`   
                `<td>`   
                    `@Html.DisplayFor(modelItem => item.Address)`   
                `</td>`   
                `<td>`   
                    `@Html.DisplayFor(modelItem => item.Email)`   
                `</td>`   
                `<td>`   
                    `@Html.DisplayFor(modelItem => item.ContactNo)`   
                `</td>`   
                `<th>`   
                    `@Html.CheckBoxFor(modelItem => item.IsActive, new { @disabled = "disabled" })`   
                `</th>`   
                `<td>`   
                    `@Html.ActionLink(" ", "CreateUpdate", new { CustomerId = item.CustomerId }, new { @class = "fa fa-edit", title = "Edit" })`   
                `</td>`   
                `<td>`   
                    `@Html.ActionLink(" ", "Delete", new { CustomerId = item.CustomerId }, new { @class = "fa fa-trash", title = "Delete" })`   
                `</td>`   
            `</tr>`   
        `}`   
    `</tbody>`   
`</table>`   

5. To handle the business logic of Index view, open _CustomerController.cs_ and add the following code in Index method.

> [HttpGet]   
> public ActionResult Index()   
> {   
>     List<Customer> lstCust = new List<Customer>();   
>     lstCust = objCustomerDAL.GetAllCustomers().ToList();   
>     return View(lstCust);   
> }   

**Create\Update**
The CreateUpdate view will enable us to create or update a customer. Open _CustomerController.cs_, add the code action method CreateUpdate.

> public ActionResult CreateUpdate()   
> {   
>       return View();   
> }

1. Right-click on _View()_ from action method _CreateUpdate()_ then select Add View. From the dialog, Add View, use the default the View name: CreateUpdate. Check and use the default Layout page then proceed with Add.

2. Open CreateUpdate.cshtml and put the following code into it.

`@{`   
    `ViewBag.Title = "CreateUpdate";`   
    `Layout = "~/Views/Shared/_Layout.cshtml";`   
`}`   
`@model WebCRUD.Models.Customer`   
`<div class="jumbotron">`   
    `<h2>Create or update customer</h2>`   
`</div>`   
`<div class="row">`   
    `<div class="col-md-4">`   
        `@using (Html.BeginForm("CreateUpdate", "Customer", FormMethod.Post, null))`   
        `{`   
            `@Html.ValidationSummary(false, "", new { @class = "text-danger" })`   
            `@Html.HiddenFor(model => model.CustomerId)`   
            `<div class="form-group">`   
                `@Html.LabelFor(model => model.FirstName, htmlAttributes: new { @class = "control-label" })`   
                `@Html.EditorFor(model => model.FirstName, new { htmlAttributes = new { @class = "form-control", placeholder = "First Name" } })`   
                `@Html.ValidationMessageFor(model => model.FirstName, "", new { @class = "text-danger" })`   
            `</div>`   
            `<div class="form-group">`   
                `@Html.LabelFor(model => model.LastName, htmlAttributes: new { @class = "control-label" })`   
                `@Html.EditorFor(model => model.LastName, new { htmlAttributes = new { @class = "form-control", placeholder = "Last Name" } })`   
                `@Html.ValidationMessageFor(model => model.LastName, "", new { @class = "text-danger" })`   
            `</div>`   
            `<div class="form-group">`   
                `@Html.LabelFor(model => model.Address, htmlAttributes: new { @class = "control-label" })`   
                `@Html.EditorFor(model => model.Address, new { htmlAttributes = new { @class = "form-control", placeholder = "Address" } })`   
                `@Html.ValidationMessageFor(model => model.Address, "", new { @class = "text-danger" })`   
            `</div>`   
            `<div class="form-group">`   
                `@Html.LabelFor(model => model.Email, htmlAttributes: new { @class = "control-label" })`   
                `@Html.EditorFor(model => model.Email, new { htmlAttributes = new { @class = "form-control", placeholder = "Email Address" } })`   
                `@Html.ValidationMessageFor(model => model.Email, "", new { @class = "text-danger" })`   
            `</div>`   
            `<div class="form-group">`   
                `@Html.LabelFor(model => model.ContactNo, htmlAttributes: new { @class = "control-label" })`   
                `@Html.EditorFor(model => model.ContactNo, new { htmlAttributes = new { @class = "form-control", placeholder = "Contact No." } })`   
                `@Html.ValidationMessageFor(model => model.ContactNo, "", new { @class = "text-danger" })`   
            `</div>`   
            `<div class="form-group">`   
                `<input type="submit" value="Save" class="btn btn-primary" />`   
                `@Html.ActionLink("Cancel", "Index", "Customer", null, new { @class = "btn btn-default" })`   
            `</div>`   
        `}`   
    `</div>`   
`</div>`   

3. To handle the business logic of creating or update the view, open CustomerController.cs and add the following code:

> [HttpGet]   
> public ActionResult CreateUpdate(int? CustomerId)   
> {   
>     Customer objCust = new Customer();   
>     if (CustomerId != null)   
>         objCust = objCustomerDAL.GetCustomerById(CustomerId);   
>     return View(objCust);   
> }   
> [HttpPost]   
> public ActionResult CreateUpdate(Customer cust)   
> {   
>      //Validate fields   
>      if (ModelState.IsValid)   
>      {   
>           //Check if new or existing customer   
>           if (cust.CustomerId != 0)   
>                //update customer details   
>                objCustomerDAL.UpdateCustomerById(cust);   
>           else   
>                //create new customer   
>                objCustomerDAL.CreateCustomer(cust);   
>            //redirect to the main page   
>            return RedirectToAction("Index");   
>       }   
>       return View(cust);   
> }   

4. As you can observe that we have two CreateUpdate action methods, one for HttpGet and another for HttpPost.The HttpGet CreateUpdate action method will fetch the customer data and populates the fields. Once the user clicks on Save button after updating the record, a Post request will be generated which is handled by HttpPost create or update action method. Once successfully created or updated, it will redirect to Index View.

**Delete**
1. Delete view will help us to remove customer data. To handle the business logic of the Delete view, open CustomerController.cs and add the following code.

> [HttpGet]   
> public ActionResult Delete(int CustomerId)   
> {   
>      objCustomerDAL.DeleteCustomerById(CustomerId);   
>      return RedirectToAction("Index");   
> }   

2. The Delete action method accepts only one parameter which is used to delete a specific customer.

**Conclusion**

We have learned to create an MVC Web application base on ASP.NET and C# by performing CRUD Operations with a basic example of a Customer Record Management System.

























