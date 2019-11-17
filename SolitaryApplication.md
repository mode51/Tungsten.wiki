Tungsten.SolitaryApplication was designed to be as simple as possible.  The example here shows how easy it is to implement.

This typical implementation:
```cs
    static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            Application.EnableVisualStyles();
            Application.SetCompatibleTextRenderingDefault(false);
            Application.Run(new frmMain());
        }
    }
```
Becomes
```cs
    static class Program
    {
        /// <summary>
        /// The main entry point for the application.
        /// </summary>
        [STAThread]
        static void Main()
        {
            // Passing true into the second argument automatically notifies any existing instance to activate
            var instance = W.SolitaryApplication.RegisterInstance("MyApplicationName", true);
            if (instance != null)
            {
                using (instance)
                {
                    Application.EnableVisualStyles();
                    Application.SetCompatibleTextRenderingDefault(false);
                    var mainform = new frmMain();
                    instance.Activate += (o, e) => { mainform.Show(); mainform.Activate(); };
                    Application.Run(mainform);
                }
            }
        }
    }
```