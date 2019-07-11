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
