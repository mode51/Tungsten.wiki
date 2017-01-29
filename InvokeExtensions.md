InvokeExtensions is a static class exposing extension methods which make it easier to test and handle InvokeRequired.

    private void InvokeExSample()
    {
        this.InvokeEx(() => {
            //Do something on the UI thread
            someTextBox.Text = "some new value";
        });
    }
