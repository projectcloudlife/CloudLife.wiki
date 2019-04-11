#Clound Life
Files Saas

## Testing controller
1) Add Route attribute and TestController attribute to the class.
```csharp
    [Route("api/[controller]")]
    [TestController]
    [ApiController]
    public class TestController : ControllerBase
    {
    }
```
2) Write action and add the action Route attribute, make sure the action returns bool(true = test successed, false = test failed).
```csharp
    [HttpGet]
    [Route("userrepo")]
    public ActionResult<bool> UserRepoTest()
    {
    	Random rnd = new Random();
    	return rnd.Next(100) % 2 == 0;
    }
```
3) navigate to "/tests" route and check out your test.
