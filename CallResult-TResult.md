CallResult\<TResult\> is the generic form of CallResult with which you can return a success/failure, an exception and a result.

    private CallResult<int> CalculateAge()
    {
        var result = new CallResult<int>(); //defaults: Success=False, Result=0, Exception=null
        try
        {
            result.**Result **= 22; //no real calculations in this sample
            result.Success = true; //only set Success to true if everything succeeds
        }
        catch (Exception e)
        {
          //if an exception occurs, capture it
          result.Exception = e;
        }
        return result;
    }