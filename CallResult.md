CallResult is a class to be used as a function return value.  You can return success or failure and an exception if desired.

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