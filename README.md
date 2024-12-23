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

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/48a8ec95-f7c3-4185-b1d5-ab272d3dab29)

**Code of thid model:**

        public class Difficulty
            {
                public Guid Id { get; set; }
                public string Name { get; set; }
            }

**Region.cs**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/21b5ba66-5824-45f7-97b9-23b96b630bcf)

**Code of this model:**

    public class Region
    {
        public Guid Id { get; set; }
        public string Code { get; set; }
        public string Name { get; set; }
        public string? RegionImgUrl { get; set; }
    }

**N:B: ? sign for RegionImgUrl is given as make it nullable value**

**Walk.cs**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/cd5c270e-708a-4697-b001-a7cb3dd3cbb2)

**Code of this model:**
    
    public class Walk
    {
        public Guid Id { get; set; }
        public string Name { get; set; }
        public string Description{ get; set; }
        public double LengthInKm{ get; set; }
        public string WalkImgUrl{ get; set; }
        public Guid RegionId{ get; set; }
        public Guid DifficultyId{ get; set; }

        public Region Region { get; set; }
        public Difficulty Difficulty { get; set; }
    }


**N:B: In Walk class we are noticing two extra property Region and Difficulty. In our database a Walk can have a region and a Difficulty.**
**That means Walk, Region and Difficulty are connected by One to one Relationship.**

### Download -> required package from nuget package manager:

**Now need to download two package for doing EF core work:**

* Microsoft.EntityFrameworkCore.SqlServer
* Microsoft.EntityFrameworkCore.Tools

**How to download? Follow the given screen shot**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/b3c0992b-a589-45c6-9172-1e05c3dd5a46)

**Search for what you want and download it.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/547639b1-e10f-49ff-8e32-b645e864e95f)





### DbContext class

* **Maintaining Connection to Db**
* **Track Changes**
* **Perform CRUD Operation.**
* **Bridge between DOmain Models and the database.**

**To create a DbContext class we need to create a DbContext File inside project. Follow the screen shot given below**
**Then we need to add all of the models here in this dbContext file to generate in database.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/aae40c1e-b74c-4e54-ba16-c7223eb7c7ee)

### Connection String

**Need to add a connection string which help us to talk with desired database. In the connection string we need to specifiy server name, database name etc.**

        "ConnectionStrings": {
            "DefaultConnection": "Server=FRAGILE;Database=NZWalks;Trusted_Connection=True;TrustServerCertificate=True;"
        
          }

**Need to add this connection string inside "appsettings.json". Just follow screen shot given below.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/2606a3b8-a7ff-4c9f-86e0-baf01bac9ef3)


### Dependency Injection

* **Design pattern to increase maintainability, testability**
* **DI built into ASP.NET Core**
* **DI container is responsible for creating and managing instances.**

**To add DbContext file to use DI, we need to add as a service in Program.cs**

        builder.Services.AddDbContext<ApplicationDbContext>(options =>
        options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));


**N:B: We get "DefaultConnection" from appsettings.json(with this name we set the connection string)**

**Any confusion? Just follow the screen shot given below:**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/6865baed-133f-4d1e-ab77-eee5b74909c4)

**After this we can call DbContext with the help of Dependency Injection.**

### Run Migration:

**Now need to run migration command so that our created model are being added in dataase.**

**Open the console by following the given screen shot**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/15d698b8-d0a1-4c7d-b777-3efe2b5f7b33)

**Now run two commands:**

        add-migration "any comment"
        
        update-database


**Now your created all tables are being added in database. TEHEE**

# Section 3

## Action Method

**Now let's see, is database working fine or not!**
**Let's create a controller and try to fetch data from database.**

        ﻿using Microsoft.AspNetCore.Http;
        using Microsoft.AspNetCore.Mvc;
        using NZWalks.API.Models.Domain;
        using NZWalks.API.Models.DTO;
        
        namespace NZWalks.API.Controllers
        {
            [Route("api/[controller]")]
            [ApiController]
            public class RegionsController : ControllerBase
            {
                private readonly ApplicationDbContext _context;
                public RegionsController(ApplicationDbContext context)
                {
                    _context = context;
                }
        
                //Get all region
                [HttpGet]
                public IActionResult GetAll()
                {
                    var regions = _context.Regions.ToList();
        
                    if (regions == null)
                    {
                        return NotFound();
                    }      
        
                    return Ok(regions);
                }
        
                //Get single region
                [HttpGet("{id}")]
                public IActionResult GetById([FromRoute] Guid id)
                {
                    var regions = _context.Regions.Where(e => e.Id == id).FirstOrDefault();
                    if (regions == null)
                    {
                        return NotFound();
                    }

                    return Ok(regions);
                }
            }
        }

## DTO - Data Transfer Objects

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/fbcbcf9d-1d13-4564-ab31-82953a974ddb)


* **Used to transfer data between different layers.**
* **Typically contain a subset of the properties in the domain model.**
* **For example transferring data over a network.**


### Advantage of DTOs

* **Separations of concerns: It makes loose couple**
* **Performance: Through DTO we can get speceific property from client which give us the more performance(Though we don't need to get all property from user)**
* **Security**
* **Versioning**


**From now Users only can be interracted with DTOs. We won't give the access of Main/Domain Models to the users**


**Now Let's add the dto in our previous controller:**

**For this we need to add a DTO Model**

***Now First we need to create a DTO folder inside Models Folder -> RegionDto.cs***

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/4eed9f09-e643-4297-8776-84c4be8864c6)

**RegionDto.cs:**

        ﻿namespace NZWalks.API.Models.DTO
        {
            public class RegionDto
            {
                public Guid Id { get; set; }
                public string Code { get; set; }
                public string Name { get; set; }
                public string RegionImgUrl { get; set; }
            }
        }


***Now Secondly we need to update controller***

**RegionsController.cs**


        using Microsoft.AspNetCore.Http;
        using Microsoft.AspNetCore.Mvc;
        using NZWalks.API.Models.Domain;
        using NZWalks.API.Models.DTO;
        
        namespace NZWalks.API.Controllers
        {
            [Route("api/[controller]")]
            [ApiController]
            public class RegionsController : ControllerBase
            {
                private readonly ApplicationDbContext _context;
                public RegionsController(ApplicationDbContext context)
                {
                    _context = context;
                }
        
                //Get all region
                [HttpGet]
                public IActionResult GetAll()
                {
                    var regions = _context.Regions.ToList();
        
                    if (regions == null)
                    {
                        return NotFound();
                    }
        
                    var regionsDto = new List<RegionDto>();
                    foreach (var region in regions)
                    {
                        regionsDto.Add(new RegionDto() {
                            Id = region.Id,
                            Name = region.Name,
                            Code = region.Code,
                            RegionImgUrl = region.RegionImgUrl
                        });
                    }
        
        
                    return Ok(regionsDto);
                }
        
                //Get single region
                [HttpGet("{id}")]
                public IActionResult GetById([FromRoute] Guid id)
                {
                    var regions = _context.Regions.Where(e => e.Id == id).FirstOrDefault();
                    if (regions == null)
                    {
                        return NotFound();
                    }
        
                    var regionDto = new RegionDto()
                    {
                        Id = regions.Id,
                        Name = regions.Name,
                        Code = regions.Code,
                        RegionImgUrl = regions.RegionImgUrl
                    };
        
                    return Ok(regionDto);
                }
            }
        }


## Asynchronous

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/5b4da2e6-daa1-4f85-ad79-7d757f12867b)


**In asp.net core when we try fetch or do any type of operation with EF core. All of the operations are being ran one by one(synchronously).**
**In here there is one problem if any EF Core operation required a lil bit of time then the whole application gonna stuck on that operation which is not a good way to do.**

**To solve this we can make all of the Action method asynchronous and will add await keyword with all of the operation.**


### Let's convert our RegionController to Asynchronous:

        using Microsoft.AspNetCore.Http;
        using Microsoft.AspNetCore.Mvc;
        using Microsoft.EntityFrameworkCore;
        using NZWalks.API.Models.Domain;
        using NZWalks.API.Models.DTO;
        
        namespace NZWalks.API.Controllers
        {
            [Route("api/[controller]")]
            [ApiController]
            public class RegionsController : ControllerBase
            {
                private readonly ApplicationDbContext _context;
                public RegionsController(ApplicationDbContext context)
                {
                    _context = context;
                }
        
                //Create Region
                [HttpPost]
                public async Task<IActionResult> Create([FromForm] AddRegionDto addRegionDto)
                {
                    var region = new Region() {
                        Name = addRegionDto.Name,
                        Code = addRegionDto.Code,
                        RegionImgUrl = addRegionDto.RegionImgUrl,
                    };
        
                    await _context.Regions.AddAsync(region);
                    await _context.SaveChangesAsync();
        
                    var regionDto = new RegionDto()
                    {
                        Id = region.Id,
                        Name = region.Name,
                        Code = region.Code,
                        RegionImgUrl = region.RegionImgUrl,
                    };
        
                    return CreatedAtAction(nameof(GetById), new { id = regionDto.Id }, regionDto);
                }
        
                //Get all region
                [HttpGet]
                public async Task<IActionResult> GetAll()
                {
                    var regions = await _context.Regions.ToListAsync();
        
                    if (regions == null)
                    {
                        return NotFound();
                    }
        
                    var regionsDto = new List<RegionDto>();
                    foreach (var region in regions)
                    {
                        regionsDto.Add(new RegionDto() {
                            Id = region.Id,
                            Name = region.Name,
                            Code = region.Code,
                            RegionImgUrl = region.RegionImgUrl
                        });
                    }
        
        
                    return Ok(regionsDto);
                }
        
                //Get single region
                [HttpGet("{id}")]
                public async Task<IActionResult> GetById([FromRoute] Guid id)
                {
                    var regions = await _context.Regions.Where(e => e.Id == id).FirstOrDefaultAsync();
                    if (regions == null)
                    {
                        return NotFound();
                    }
        
                    var regionDto = new RegionDto()
                    {
                        Id = regions.Id,
                        Name = regions.Name,
                        Code = regions.Code,
                        RegionImgUrl = regions.RegionImgUrl
                    };
        
                    return Ok(regionDto);
                }
        
                //Update Region
                [HttpPut("{id:Guid}")]
                public async Task<IActionResult> Update([FromRoute]Guid id,[FromBody] AddRegionDto addRegionDto)
                {
                    var region = await _context.Regions.FirstOrDefaultAsync(e=>e.Id==id);
        
                    if (region == null)
                    {
                        return NotFound("You input wrong id!");
                    }
        
                    region.Name = addRegionDto.Name;
                    region.Code = addRegionDto.Code;
                    region.RegionImgUrl = addRegionDto.RegionImgUrl;
                    //_context.Regions.Update(reg);   ==Not required this line because EF core tracking these Three property
                    await _context.SaveChangesAsync();
        
                    var regionDto = new RegionDto()
                    {
                        Id= region.Id,
                        Name = region.Name,
                        Code = region.Code,
                        RegionImgUrl = region.RegionImgUrl
                    };
        
                    return Ok(regionDto);
                }
        
        
                //Delete region
                [HttpDelete("{id}")]
                public async Task<IActionResult> DeleteById([FromRoute] Guid id)
                {
                    var regions = await _context.Regions.Where(e => e.Id == id).FirstOrDefaultAsync();
                    
                    if (regions == null)
                    {
                        return NotFound();
                    }
                    _context.Regions.Remove(regions);
                    await _context.SaveChangesAsync();
        
                    //var regionDto = new RegionDto()
                    //{
                    //    Id = regions.Id,
                    //    Name = regions.Name,
                    //    Code = regions.Code,
                    //    RegionImgUrl = regions.RegionImgUrl
                    //};
        
                    return Ok("Deleted");
                }
            }
        }

* **In asynchronous Action method, will return a Task. So we need to wrapped our return type with Task.**
* **All of the EF Core operation has each of specefic Async function to do operation except Remvove. Remove operation has no async function.**


## Respository Pattern:

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/346fd134-e4a6-43de-a42b-9a935ca04093)

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/468c630e-5517-4e63-97a3-3c1bc4d3625c)


**Without Repository Pattern Controller are talked with database directly but after Adding Repository pattern, Repository talked with database through dbContext. Controller accessing those data from Repository. Controller don't know from where Repository are getting all of the data. Controller don't know anything about database or behind the scene what's going on.**

**The repository pattern is used to create an abstraction layer between the data access layer and the business layer of an application.**

**So, Repository Pattern gives us a middle layer to protect data from Controller to access directly.**

### Let's Implement it:

**Now We want to create repository pattern for RegionController.**

**First, We need to create a Folder called=> Repositories -> Interfaces**

**Inside Interfaces we will put Interfaces and Inside Repositories we will put Implemented file. Don't messed up just follow the screen shot given below.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/910fdf60-7bf5-441b-89da-b151ebfbf3ed)


**Inside Interfaces we created IRegionRepository.cs**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/44d2cd18-b473-4f08-a803-ea89d3313c49)

**Code**

        using Microsoft.AspNetCore.Mvc;
        using NZWalks.API.Models.Domain;
        using NZWalks.API.Models.DTO;
        
        namespace NZWalks.API.Repositories.Interfaces
        {
            public interface IRegionRepository
            {
                Task<List<Region>> GetRegionsAsync();
                Task<Region?> GetRegionByIdAsync(Guid id);
                Task<Region> CreateAsync(Region region);
                Task<Region?> UpdateAsync(Guid id, Region region);
                Task<Region?> DeleteByIdAsync(Guid id);
        
            }
        }


**Inside Repositories and outside Interfaces we created the Implmented file RegionRepository.cs**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/bf5314db-8a08-4d25-9bc2-f5ac47df63f6)

**Code**

        using Microsoft.EntityFrameworkCore;
        using NZWalks.API.Models.Domain;
        using NZWalks.API.Repositories.Interfaces;
        
        namespace NZWalks.API.Repositories
        {
            public class RegionRepository : IRegionRepository
            {
                private readonly ApplicationDbContext _context;
                public RegionRepository(ApplicationDbContext context)
                {
                    _context = context;
                }
        
                public async Task<Region> CreateAsync(Region region)
                {
                    await _context.Regions.AddAsync(region);
                    await _context.SaveChangesAsync();
                    return region;
                }
        
                public async Task<Region?> DeleteByIdAsync(Guid id)
                {
                    var region = await _context.Regions.FirstOrDefaultAsync(x => x.Id == id);
        
                    if (region != null)
                    {
                        _context.Regions.Remove(region);
                        await _context.SaveChangesAsync();
                        return region;
                    }
                   return null;
        
                    
                }
        
                public async Task<Region?> GetRegionByIdAsync(Guid id)
                {
                    var region= await _context.Regions.FirstOrDefaultAsync(x => x.Id == id);
                    if (region != null)
                    {
                        return region;
                    }
                    return null;
                }
        
                public async Task<List<Region>> GetRegionsAsync()
                {
                    return await _context.Regions.ToListAsync();
                }
        
                public async Task<Region?> UpdateAsync(Guid id, Region region)
                {
                    var reg = await _context.Regions.FirstOrDefaultAsync(e => e.Id == id);
        
                    if (reg == null)
                    {
                        return null;
                    }
        
                    reg.Name = region.Name;
                    reg.Code = region.Code;
                    reg.RegionImgUrl = region.RegionImgUrl;
        
                    await _context.SaveChangesAsync();
                    return reg;
                }
            }
        }

**Now, We can only access the IRegionRepository not the actual implementation file RegionRepository.**

**Now We need to add the service in Program.cs file. So, that we can use the Interface as a implmented class by DEPENDENCY INJECTION.**

**We need to add this line in Program.cs**

        builder.Services.AddScoped<IRegionRepository, RegionRepository>();
        
**Don't get hyper, just follow the screen shot given below.**
        
![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/756c542e-4f72-4c2d-a759-ed001601ab98)


**In here Scoped is a lifeCycle function. We will discuss about it later.**

**After adding as service in Program.cs, Now we can access it from any Controller.**

**Let's use IRegionRepository in RegionController.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/51d51fa9-a0bf-4ace-8999-3b81f0083d89)

**Code**
        
        using Microsoft.AspNetCore.Mvc;
        using NZWalks.API.Models.Domain;
        using NZWalks.API.Models.DTO;
        using NZWalks.API.Repositories.Interfaces;
        
        namespace NZWalks.API.Controllers
        {
            [Route("api/[controller]")]
            [ApiController]
            public class RegionsController : ControllerBase
            {
                private readonly IRegionRepository _regionRepository;
                public RegionsController(IRegionRepository regionRepository)
                {
                    _regionRepository = regionRepository;
                }
        
                //Create Region
                [HttpPost]
                public async Task<IActionResult> Create([FromForm] AddRegionDto addRegionDto)
                {
                    var region = new Region() {
                        Name = addRegionDto.Name,
                        Code = addRegionDto.Code,
                        RegionImgUrl = addRegionDto.RegionImgUrl,
                    };
        
                    region=await _regionRepository.CreateAsync(region);
        
                    var regionDto = new RegionDto()
                    {
                        Id = region.Id,
                        Name = region.Name,
                        Code = region.Code,
                        RegionImgUrl = region.RegionImgUrl,
                    };
        
                    return CreatedAtAction(nameof(GetById), new { id = regionDto.Id }, regionDto);
                }
        
                //Get all region
                [HttpGet]
                public async Task<IActionResult> GetAll()
                {
                    var regions = await _regionRepository.GetRegionsAsync();
        
                    if (regions == null)
                    {
                        return NotFound();
                    }
        
                    var regionsDto = new List<RegionDto>();
                    foreach (var region in regions)
                    {
                        regionsDto.Add(new RegionDto() {
                            Id = region.Id,
                            Name = region.Name,
                            Code = region.Code,
                            RegionImgUrl = region.RegionImgUrl
                        });
                    }
        
        
                    return Ok(regionsDto);
                }
        
                //Get single region
                [HttpGet("{id}")]
                public async Task<IActionResult> GetById([FromRoute] Guid id)
                {
                    var regions = await _regionRepository.GetRegionByIdAsync(id);
                    if (regions == null)
                    {
                        return NotFound();
                    }
        
                    var regionDto = new RegionDto()
                    {
                        Id = regions.Id,
                        Name = regions.Name,
                        Code = regions.Code,
                        RegionImgUrl = regions.RegionImgUrl
                    };
        
                    return Ok(regionDto);
                }
        
                //Update Region
                [HttpPut("{id:Guid}")]
                public async Task<IActionResult> Update([FromRoute]Guid id,[FromBody] AddRegionDto addRegionDto)
                {
                    var region = new Region()
                    {
                        Name = addRegionDto.Name,
                        Code = addRegionDto.Code,
                        RegionImgUrl = addRegionDto.RegionImgUrl
                    };
        
                    var regionModel=await _regionRepository.UpdateAsync(id, region);
        
        
                    var regionDto = new RegionDto()
                    {
                        Id= regionModel.Id,
                        Name = regionModel.Name,
                        Code = regionModel.Code,
                        RegionImgUrl = regionModel.RegionImgUrl
                    };
        
                    return Ok(regionDto);
                }
        
        
                //Delete region
                [HttpDelete("{id:Guid}")]
                public async Task<IActionResult> DeleteById([FromRoute] Guid id)
                {
                    var region = await _regionRepository.DeleteByIdAsync(id);
                    if(region == null)
                    {
                        return NotFound();
                    }
        
                    return Ok("Deleted");
                }
            }
        }
        
## Auto Mapper

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/6ce43e77-389e-4b25-9055-43b54768a856)

### First We need to download these two Auto Mapper related package from Nugget Package Manager.

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/2f7398aa-1183-4e6c-8466-c737bd951378)

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/dc4ebe0b-89cf-4a3f-9f49-5f782b618476)


**After downloading these package, create a folder in base project called "Mappings" (It is not mandatory to create a folder called "Mappings". Just for our own good we did it)**


**We need to map from Region to RegionDto. For this First we need to create a file called "AutoMapperProfiles" inside "Mappings" folder. Inside "AutoMapperProfiles" we will add our desired mapping model like the scrren shot given below.**

**ReverseMap() is used to map vise versa.**


![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/3058f2de-fa21-4290-9e6e-562cdeabf8ed)


**Now we need to introduce this AutoMapperProfiles to our application. To do that we need to add in Program.cs like the way showed in ss given below.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/325f437d-de8f-49bb-b7ba-95c4b468714a)


**Now let's add in our controller and use this map.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/7f64f353-505a-4392-8ee5-ed7d2f607184)

**we are mapping regionsDomain to List of RegionDto**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/52c397dd-19f4-4cb0-9d88-4fb2a4ee8c80)

# Section 4

## Seeding Data

**First let's learn how to open c# interactive window. In this interactive window we can write plain c# code.**

![image](https://github.com/Ridowan-sajid/Asp.net_core_Web-API/assets/83457290/5dcbd3fb-0a2f-4bf0-a15e-9e38a19ebd66)


**In our future we may need to generate Guid by ourself for testing purpose. How ? paste the code from given below**

        Guid.NewGuid()

**Now generate guid as many as you want.**

**Now let's seed the data:**

**Go to "ApplicationDbContext"**

        ﻿using Microsoft.EntityFrameworkCore;
        using NZWalks.API.Models.Domain;
        
        namespace NZWalks.API
        {
            public class ApplicationDbContext:DbContext
            {
                public ApplicationDbContext(DbContextOptions dbContextOptions):base(dbContextOptions) { }
        
                public DbSet<Region> Regions { get; set; }
                public DbSet<Walk> Walks { get; set; }
                public DbSet<Difficulty> Difficulties { get; set; }
        
                protected override void OnModelCreating(ModelBuilder modelBuilder)
                {
                    base.OnModelCreating(modelBuilder);
        
                    var difficulties = new List<Difficulty>()
                    {
                        new Difficulty()
                        {
                            Id=Guid.Parse("e71ce98e-bed5-4d99-a79e-8d6f1250b5ec"),
                            Name="Easy"
                        },
                        new Difficulty()
                        {
                            Id=Guid.Parse("972a14b6-f687-4c2c-b1e2-f9f72dc64965"),
                            Name="Medium"
                        },
                        new Difficulty()
                        {
                            Id=Guid.Parse("bf2e778e-4ef5-4d1c-a96e-49aff2fb902e"),
                            Name="Hard"
                        }
                    };
        
                    modelBuilder.Entity<Difficulty>().HasData(difficulties);
                }
            }
        }



**Next need to add these as migration. So, run these two commands:**

        Add-Migration "Difficulty Seed Added"

        Update-Database


## Adding Custom attribute:

**First Need to create a Folder to store the attribute file**

![image](https://github.com/user-attachments/assets/a024a4d1-4c29-42fd-a012-4755c8806d52)

**After that we can remove the condition from each and every controller and use that attribute:**
![image](https://github.com/user-attachments/assets/348d1b51-ee75-4382-ac2f-3f29492d6fdb)
![image](https://github.com/user-attachments/assets/1e5c1936-b89e-4256-a1a5-d5e2a50da820)

## Adding Sorting, Filtering and Pagination

**Controller:**

        [HttpGet]
        public async Task<IActionResult> GetAllWalk([FromQuery]string? filterOn, [FromQuery] string? filterQuery, [FromQuery] string? sorting, [FromQuery] bool? isAssending, [FromQuery] int pageNumber=1, [FromQuery] int pageSize=100)
        {
            var res=await _walkRepository.GetWalksAsync(filterOn,filterQuery,sorting,isAssending,pageNumber,pageSize);
            if (res == null)
            {
                return NotFound();
            }
            return Ok(_mapper.Map<List<WalkDto>>(res));
            
        }

**Repository Interface:**

        Task<List<Walk>> GetWalksAsync(string? filterOn=null,string? filterQuery=null,string? sorting=null,bool? isAssending=true, int pageNumber=1, int pageSize=100);



**Repository:**

        
        public async Task<List<Walk>> GetWalksAsync(string? filterOn=null,string? filterQuery=null,string? sorting=null,bool? isAssending=true, int pageNumber=1,int pageSize=100)
        {
            var walks = _dbContext.Walks.Include("Region").Include("Difficulty").AsQueryable();
         
            //Filtering
            if(string.IsNullOrWhiteSpace(filterOn)==false && string.IsNullOrWhiteSpace(filterQuery)==false)
            {
                if(filterOn.Equals("Name",StringComparison.OrdinalIgnoreCase))
                {
                    walks=walks.Where(x=>x.Name.Contains(filterQuery));
                }
            }

            //Ordering
            if(string.IsNullOrWhiteSpace(sorting)==false)
            {
                if (sorting.Equals("Name", StringComparison.OrdinalIgnoreCase))
                {
                    walks = isAssending??true ? walks.OrderBy(x => x.Name) : walks.OrderByDescending(x => x.Name);
                }
                if (sorting.Equals("LengthInKm", StringComparison.OrdinalIgnoreCase))
                {
                    walks = isAssending ?? true ? walks.OrderBy(x => x.LengthInKm) : walks.OrderByDescending(x => x.LengthInKm);
                }
            }

            //Pagination

            var skipResult = (pageNumber - 1) * pageSize;


            return await walks.Skip(skipResult).Take(pageSize).ToListAsync();
            //return await _dbContext.Walks.Include("Region").Include("Difficulty").ToListAsync();
        }





## Authentication & Authorization:


![image](https://github.com/user-attachments/assets/e0c1cba9-87cd-4f1a-a50a-628e6d53a6c1)

![image](https://github.com/user-attachments/assets/ea149e2c-fa68-4dbc-8890-20b82588d007)

**To add authentication & Authorization, we need to download some packages**

* Microsoft.AspNetCore.Authentication.JwtBearer
* Microsoft.IdentityModel.Tokens
* System.IdentityModel.Tokens.Jwt
* Microsoft.AspNetCore.Identity.EntityFrameworkCore

**First Need to set configuration for jwt in appsettings.**
![image](https://github.com/user-attachments/assets/7437dbd9-9a4b-4c3a-9ab0-9c24314265ce)

**Next we need to add JWT in services(Which is Program.cs file)**

![image](https://github.com/user-attachments/assets/8f56d4c5-cadd-467a-a0de-59622807a1ed)

![image](https://github.com/user-attachments/assets/d764c3bb-c1c2-4fc1-b838-f895d0726bbb)


# Section 6

## Serilog

**To store log we use serilog. It is a third party logger package to track log.**

**Required Package:**

* Serilog
* Serilog.AspNetCore
* Serilog.Sinks.Console
* Serilog.Sinks.File

**Adding Serilog as a service:**

![image](https://github.com/user-attachments/assets/57dc56b8-4f4e-411c-8695-eed3ecf2de94)


**We can set MinimumLevel : Information, Warning, Error, Debug, Fatal etc. We will set in application as our need. Based on this we will add level in Controller function too.**

**Now let's add serilog in a controller to test:**

![image](https://github.com/user-attachments/assets/841493d8-3622-4ee2-85a5-ecb673917adc)

**Now I can use this logger property inside our desired function from this controller.**

![image](https://github.com/user-attachments/assets/8e695a0a-ad9c-461d-9a43-aa722dbbb854)

**After running this api or function we can see the log in command prompt.**


**Let's see the result:**

![image](https://github.com/user-attachments/assets/f97fc873-084c-4c81-8ad2-30414c1d1016)

**N:B: I just sent those data by serializing regionsDomain.**

**If we change the minimumLevel fromInformation to Warning, Error or anything else inside Program.cs. Then we won't see the information in cmd through logger from that api or function.**

**If we set:**

        MinimumLevel to Warning

**Then we need to change the logger in function or api too(Ex.):**

        logger.LogWarning("This is a warning log");
        logger.LogError("This is a Error log");

**By using Warning level we can see the error log too.[dunno why]**
        

**Let's add in a real example:**

![image](https://github.com/user-attachments/assets/308ac421-1aa6-41fc-94c4-6a1738fb4355)


**In here if we get any error it will be in cmd as log.**

**First we send the exception and then we were sending the custom error text from try block.[logger.LogError(Exception exception, string message, params object[] args);  We can see there are an Exception parameter to accept Exception. Thats why we are able to add ex with ex.Message]**


**You did a great job now you can log anything.**


### Now We will log in a file:

![image](https://github.com/user-attachments/assets/fe662b1e-5870-4542-90a0-4eff57266ff8)



**It will go to the Logs folder and create a file called: "NzWalks_Log.txt". Here in this file we will store all log.**
**By giving Minute as rollingInterval, we are saying that after 1 minute a new file will be created to record log. Old one will be in the folder.**
**rollingInterval can be minute, hour, day, year, infintee etc.**

**Now you are done. Nothing need to change anywhere.**



![image](https://github.com/user-attachments/assets/ad42da85-c4eb-406c-a66b-c9b24c9b2e22)
**Here is the output. After one minute a new file with new log has been created.**





## Global Exception Handling By a Middleware

**For recap first learn about Middleware: https://vivasoftltd.com/understanding-net-middleware/**

**First Need to Create a Folder called Middleware then a middleware file:**

![image](https://github.com/user-attachments/assets/7cbb3bd6-93c3-46ad-82e3-d3a709e2c41f)


**Put this code into that file:**

  

    ﻿using Microsoft.Extensions.Logging;
    using System.Net;
    
    namespace NZWalks.API.Middlewares
    {
        public class ExceptionHandlerMiddleware
        {
            private readonly ILogger<ExceptionHandlerMiddleware> logger;
            private readonly RequestDelegate next;
    
           public ExceptionHandlerMiddleware(ILogger<ExceptionHandlerMiddleware> logger,
               RequestDelegate next)
           {
               this.logger = logger;
               this.next = next;
           }
   
   
           public async Task InvokeAsync(HttpContext httpContext)
           {
               try
               {
                   await next(httpContext);
               }
               catch (Exception ex)
               {
                   var errorId = Guid.NewGuid();
   
                   // Log This Exception
                   logger.LogError(ex, $"{errorId} : {ex.Message}" );
   
                   // Return A Custom Exrror Response
                   httpContext.Response.StatusCode = (int)HttpStatusCode.InternalServerError;
                   httpContext.Response.ContentType = "application/json";
   
                   var error = new
                   {
                       Id = errorId,
                       ErrorMessage = "Something went wrong! We are looking into resolving this."
                   };
   
                   await httpContext.Response.WriteAsJsonAsync(error);
               }
           }
       }
    }



**Main thing is the middleware will take the HttpContext(HttpContext provides information about the request, the response, and other details(all the data) about the client-server interaction for that specific request.) and then the httpContext will go through the InvokeAsync() function. If any error occured it will go to the catch block, if not then because of next(httpContext), this middleware is effectively passing control to the next component in the pipeline. If any error occured then we are changing the httpContext response(like status code) which will effect in the response to the user**

**[PipeLine example: [Request] -> [Middleware1] -> [ExceptionHandlerMiddleware] -> [Controller/Action] ]**

**lastly we need to add this as service in program.cs**

![image](https://github.com/user-attachments/assets/b98181be-b020-43ef-8a2e-3507c934e659)




**Well Done. Now its ready to use.**

## Let's Learn Versioning


![image](https://github.com/user-attachments/assets/30f6addf-aec4-4885-8d2e-5ce984a2e076)

![image](https://github.com/user-attachments/assets/bdd2adea-01ae-4aa1-a6c7-85e0189bb7af)

**Let's Versioning a test Project**


**First we need to install a package:**

    Install-Package Asp.Versioning.Mvc
    Install-Package Asp.Versioning.Mvc.ApiExplorer

**Then need to add versioning as service in program.cs**

//Adding Versioning
var apiVersioningBuilder = builder.Services.AddApiVersioning(o =>
{
    o.AssumeDefaultVersionWhenUnspecified = true;
    o.DefaultApiVersion = new ApiVersion(1, 0);
    o.ReportApiVersions = true;
    o.ApiVersionReader = ApiVersionReader.Combine(
        new QueryStringApiVersionReader("api-version"),
        new HeaderApiVersionReader("X-Version"),
        new UrlSegmentApiVersionReader());
}).AddApiExplorer(
    options =>
    {
        options.GroupNameFormat = "'v'VVV";
        options.SubstituteApiVersionInUrl = true;
    });


**Two model required for two individual version(Optional just showing how to use two model):**

![image](https://github.com/user-attachments/assets/96c735ce-e083-4a14-b339-a8d54257fc13)


**Created two api function in same controller (We Are doing URI VERSIONING)**


    [ApiVersion("1.0")] 
    [ApiVersion("2.0")] 
    [Route("api/v{version:apiVersion}/[Controller]")]
    [ApiController]
    public class TeamController: ControllerBase
    {
      [HttpGet("GetTeam")]
      [MapToApiVersion("1.0")]
      public IActionResult GetV1()
      {
          return Ok("V1 Get to be implemented");
      }
      [HttpGet("GetTeam")]
      [MapToApiVersion("2.0")]
      public IActionResult GetV2()
      {
           return Ok("V2 Get to be implemented");
      }
    }

**Important:**
**[Route("api/v{version:apiVersion}/[Controller]")]**

**In Route if we remove "v{version:apiVersion}/" then it will be converted to QueryVersioning or HeaderVersioning. Because then there will be two option for versioning Either we can specify version in query by using: ?api-version=2 or we can send in header: X-Version=2.
Why these name because we configure these name in Program.cs.**


**All done. Now if we want to call any specific version (v2): https://localhost:7243/api/v2/controllerName**

**Follow this link to learn more: https://vivasoftltd.com/api-versioning-in-asp-net-core/**

## Caching with Redis

**Redis is commonly used to improve application performance by providing a fast, in-memory key-value data store for caching and session management.**

**There are In memory caching too. But in memory caching is not centralized. Let's discuss what I am saying by comparing them**
**In in-memory caching: Data is stored in the memory of the application server where the ASP.NET Core app is running. If we use multiple servers in a distributed system. We can't access the cache memory.**
**Redis Data is stored in an external, centralized, in-memory key-value store. That means from any server we can access the data.**

![image](https://github.com/user-attachments/assets/2f23ebc6-ec7f-40a3-b561-733d58debb37)

### Implementation:

**We can download redis externally or we can download it through docker, Let's download it with docker.**
  
       docker run --name redis-cache -p 90:6379 -d redis

**Here, we create a new Docker container and run it. The --name redis-cache flag sets the name of this container to “redis-cache”.**
**We map the host machine’s port to the Redis container’s port with the -p 90:6379 flag. Here, “6379” is the default port for Redis that is mapped to port 90 of the host machine. We can select any available port here.**


**Need to install two package:**

    Microsoft.Extensions.Caching.StackExchangeRedis
    StackExchange.Redis

**Then we need to add the redis address in appsetttings.json.**

![image](https://github.com/user-attachments/assets/7720d833-3ea6-4a9c-82a5-330feb539506)

           "RedisConn": "localhost:90"


**Now we have to add as a service in program.cs**

![image](https://github.com/user-attachments/assets/48b5968c-b3e0-4eda-ae4b-a67ee9349970)

        builder.Services.AddStackExchangeRedisCache((e) =>
       {
           e.Configuration = builder.Configuration.GetConnectionString("RedisConn");
           e.InstanceName = "redisTest";
       });

**Now create an interface and class for redis cache.**

![image](https://github.com/user-attachments/assets/78f0806e-a8e1-4427-870b-d7db3c2c87bb)

         using System;
         using System.Collections.Generic;
         using System.Linq;
         using System.Text;
         using System.Threading.Tasks;
         
         namespace ECommerce.DAL.Repository.IRepository
         {
             public interface IRedisCacheRepository
             {
                 T? GetData<T>(string key);
                 void SetData<T>(string key, T data);
             }
         }


![image](https://github.com/user-attachments/assets/d1f7365c-f420-4d75-ad66-72e900ab9fb1)

            using ECommerce.DAL.Repository.IRepository;
            using Microsoft.Extensions.Caching.Distributed;
            using System;
            using System.Collections.Generic;
            using System.Linq;
            using System.Text;
            using System.Text.Json;
            using System.Threading.Tasks;
            
            namespace ECommerce.DAL.Repository
            {
                public class RedisCacheRepository : IRedisCacheRepository
                {
                    private readonly IDistributedCache Cache;
            
                    public RedisCacheRepository(IDistributedCache _cache)
                    {
                        Cache = _cache;
                    }
            
            
                    public T? GetData<T>(string key)
                    {
                        var data = Cache?.GetString(key);
                        if (data == null) { 
                            return default(T); 
                        }
            
                        return JsonSerializer.Deserialize<T>(data);
                    }
            
                    public void SetData<T>(string key, T data)
                    {
                        var options = new DistributedCacheEntryOptions()
                        {
                            //SlidingExpiration = TimeSpan.FromMinutes(20) // Reset expiration if accessed within 20 minutes.
                            AbsoluteExpirationRelativeToNow = TimeSpan.FromMinutes(5)
                        };
            
                        Cache.SetString(key,JsonSerializer.Serialize<T>(data),options);
                    }
                }
            }




**Don't forget to add as Dependency Injection:**

            builder.Services.AddScoped<IRedisCacheRepository, RedisCacheRepository>();


**Now add those function in desired controller and use them.**

![image](https://github.com/user-attachments/assets/049fbab6-12d9-4173-b24c-4229e37140ae)


        [HttpGet]
        public async Task<IActionResult> GetAllProduct()
        {
            var cache = redisCacheRepository.GetData<IEnumerable<Product>>("product");
            if(cache != null)
            {
                return Ok(cache);
            }
            var res = await unitOfWorkRepository.productRepository.GetAll();
            if (res == null)
            {
                return NotFound();
            }
            redisCacheRepository.SetData("product",res);
            return Ok(res);

        }

**Done.**
       
