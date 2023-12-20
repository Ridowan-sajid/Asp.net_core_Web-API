# Asp.net_core_Web-API
**To create your first web api follow the given screen shot.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/20cd90d8-6d48-4188-8f89-77d4f8826f7d)

**Try to give project and solution a different name. Because solution is like a folder, inside one solution there might be many project.**
![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/38e52bd3-e601-4422-8fd4-df2183c70a57)

**Now just make it as same as it is and click create**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/ddd7c6b0-5946-4ef2-b778-bcb0e980b45e)


# Section 2:

### LaunchSettings.json:

**All kinds of profile addresses are being kept here.**

### appSettings.json:

**connestionString and environment specific variable are being stored in appSettings.json**

### Program.cs: 

**inside Program.cs Dependency Injection and all of the services (builder.Services.AddSwaggerGen();), and all of the middlewares(ex. app.UseAuthorization();) are being stored and also it is the main file which is starting point.**

## HTTP Verbs:
        
* GET -> get all or individual data ->[HttpGet]
* POST -> Create a data -> [HttpPost]
* PUT -> Update a data -> [HttpPut]
* DELETE -> Delete a data -> [HttpDelete]
* PATCH -> Update only one property of a data -> [HttpPatch]

## Route & Controller:

**Route: Route is the address by which we can navigate to an action.**

### Controller:

**Controller is the place where we store all of the action method. A controller can have different kind of action method.**

**An example of Get Action Method**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/3a3e92bc-b048-4f4d-ba89-3cdb5b5145ef)

**With this action method we are getting all of the student list.**

## Database & Model(CF Approach)

**Model are table in database. By creating Model we can create table in database, this method is also called Code First Approach.**

**Let's create a database by ourself to know more.**

**There is a design below the text. Let's create a database based on this.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/af19dcdd-ca9b-4bb2-a40e-5727e0242ec0)

**To do this, First we need to Create a Folder called Models inside Projects. Inside the Models Folder we may create another folder called Domain. Inside Domain(If created) we will add all of our model.**

**Difficulty.cs**
![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/069ce76f-eb04-4957-8a1e-ff8bf82f31ed)

**Code of thid model:**

        public class Difficulty
            {
                public Guid Id { get; set; }
                public string Name { get; set; }
            }






