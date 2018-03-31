Extension methods to write strings to System.Console

```cs
    var message = "A console message";
    message.WriteFullConsoleLine();
    message.WriteToConsole(80 - message.Length,0); //top right, assuming the console is 80 chars wide

    //write a whole line of text at the current cursor position
    "A console message".WriteFullConsoleLine();

    // write a whole line of text to the top of the console window
    // pad unused space, to the right of the text, with underscores
    var verticalOffset = 0;
    $"Console Messages {DateTime.Now.ToShortString()}".WriteFullConsoleLine(verticalOffset, '_');

    //write text to a specific location on the console (assuming the console is 80 chars wide)
    "Top Left".WriteToConsole(0, 0);
    "Top Right".WriteToConsole(72, 0);
    "Bottom Right".WriteToConsole(68, bottomY); //where bottomY is the bottom line of the console screen
    "Bottom Left".WriteToConsole(69, bottomY); //where bottomY is the bottom line of the console screen
```
