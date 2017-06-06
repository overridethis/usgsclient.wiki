This recipe showcases how to use the UsgsLibrary using a IoC container, Ninject. 

1. Create a blank new Console Application using your code editor of choice.
2. Install the necessary Nuget Libraries.
```
Install-Package Ninject
Install-Package GeoJSON.Net -version 1.0.60-alpha
Install-Package UsgsClient
```

3. Replace the `Program.cs` with the following code.
```
using Ninject;
using Ninject.Modules;
using UsgsClient;
using UsgsClient.Quakes;

namespace SampleApp
{
    class Program
    {
        static void Main(string[] args)
        {
            var kernel = new StandardKernel(new Module());
            var svc = kernel.Get<IQuakesFeedService>();
            var quakes = svc.Summary();       
        }
    }

    public class Module : NinjectModule
    {
        public override void Load()
        {
            this.Bind<IQuakesFeedService>().ToMethod(ctx => Usgs.Quakes.Feed());
        }
    }
    
}
```
4. Run and Debug.