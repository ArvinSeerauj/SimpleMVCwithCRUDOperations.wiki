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
