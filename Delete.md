1. Delete view will help us to remove customer data. To handle the business logic of the Delete view, open CustomerController.cs and add the following code.

> [HttpGet]   
> public ActionResult Delete(int CustomerId)   
> {   
>      objCustomerDAL.DeleteCustomerById(CustomerId);   
>      return RedirectToAction("Index");   
> }   

2. The Delete action method accepts only one parameter which is used to delete a specific customer.