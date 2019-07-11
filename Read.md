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