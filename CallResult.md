CallResult is a class to be used as a function return value.  You can return success or failure and an exception if desired.

```cs
using System;
using W;

private CallResult CalculateAge()
{
    var result = new CallResult(); //defaults: Success=False, Exception=null
    try
    {
        //Do something here
        result.Success = true; //only set Success to true if everything succeeds
    }
    catch (Exception e)
    {
      //if an exception occurs, capture it
      result.Exception = e;
    }
    return result;
}
```

In the generic form you can return a success/failure, an exception and a result:

```cs
using System;
using W;

private CallResult<int> CalculateAge()
{
    var result = new CallResult<int>(); //defaults: Success=False, Result=0, Exception=null
    try
    {
        result.Result = 22; //no real calculations in this sample
        result.Success = true; //only set Success to true if everything succeeds
    }
    catch (Exception e)
    {
        //if an exception occurs, capture it
        result.Exception = e;
    }
    return result;
}
```