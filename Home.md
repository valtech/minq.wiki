# MINQ for Sitecore #

MINQ is a super light weight high performance productivity library for Sitecore with great MVC, POCO and LINQ support. Providing complete mockability via your favourite dependency injection container.

## Installation via Nuget ##

You can install the main assembly using:

```
PM> Install-Package Minq
```

You can install the mocking assembly using:

```
PM> Install-Package Minq.Mocks
```

You can install the caching assembly using:

```
PM> Install-Package Minq.Caching
```

## Using Autofac to inject Minq caching dependencies ##
In an MVC.NET site an initializer can be setup to initialise the dependency injection framework. The example below shows how to do this for Autofac.

Add the following to your AssemblyInfo.cs
```
    [assembly: PreApplicationStartMethod(
    typeof(YourNamespace.Initializer), "Initialize")]
```
Now add the following class in the correct namespace
```
    public static class Initializer
    {
        static IContainer _containerProvider;

        public static void Initialize()
        {
            var container = new ContainerBuilder();

            container.RegisterSource(new AnyConcreteTypeNotAlreadyRegisteredSource());

            container.RegisterAssemblyTypes(Assembly.Load("Minq")).AsImplementedInterfaces().InstancePerRequest();
            container.RegisterAssemblyTypes(Assembly.Load("Minq.Sitecore")).AsImplementedInterfaces().InstancePerRequest();
            container.RegisterAssemblyTypes(Assembly.Load("Minq.Sitecore")).AsImplementedInterfaces().InstancePerRequest();

            container.RegisterControllers(Assembly.GetExecutingAssembly());

            if (AppSettingsGuard.GetSafeValue("MinqCaching.Enabled", true))
            {
                RegisterMinqComponents(container);
                RegisterMinqCachingComponents(container);
            }

            _containerProvider = container.Build();

            DependencyResolver.SetResolver(new AutofacDependencyResolver(_containerProvider));
        }

        private static void RegisterMinqComponents(ContainerBuilder container)
        {
            // Sitecore
            container.RegisterType<SitecoreItemGateway>().As<ISitecoreItemGateway>().SingleInstance();
            container.RegisterType<SitecoreTemplateGateway>().As<ISitecoreTemplateGateway>().SingleInstance();
            container.RegisterType<SitecoreMediaGateway>().As<ISitecoreMediaGateway>().SingleInstance();
            container.RegisterType<SitecoreContext>().As<ISitecoreContext>().InstancePerRequest();
            container.RegisterType<SitecoreRequest>().As<ISitecoreRequest>().InstancePerRequest();

            // LINQ to Sitecore
            container.RegisterType<SItemComposer>().SingleInstance();
            container.RegisterType<SRequest>().InstancePerRequest();
            container.RegisterType<SContext>().InstancePerRequest();
        }

        private static void RegisterMinqCachingComponents(ContainerBuilder container)
        {
            int timeoutMinutes = AppSettingsGuard.GetSafeValue("MinqCaching.TimeoutMinutes", 1440);

            container.Register(c => new MicroCachedRespositoryDecorator<SitecoreItemKey, SItem>(
                                new FetchLockedRepository<SitecoreItemKey, SItem>(),
                                TimeSpan.FromMinutes(timeoutMinutes)))
                  .As<ICachedRepository<SitecoreItemKey, SItem>>()
                  .SingleInstance();

            container.Register(c => new MicroCachedRespositoryDecorator<SitecoreTemplateKey, STemplate>(
                                new FetchLockedRepository<SitecoreTemplateKey, STemplate>(),
                                TimeSpan.FromMinutes(timeoutMinutes)))
                  .As<ICachedRepository<SitecoreTemplateKey, STemplate>>()
                  .SingleInstance();

            container.Register(c => new MicroCachedRespositoryDecorator<SitecoreItemKey, SMedia>(
                                new FetchLockedRepository<SitecoreItemKey, SMedia>(),
                                TimeSpan.FromMinutes(timeoutMinutes)))
                  .As<ICachedRepository<SitecoreItemKey, SMedia>>()
                  .SingleInstance();

            container.RegisterType<CachedItemRepository>().SingleInstance();
            container.RegisterType<CachedTemplateRepository>().SingleInstance();
            container.RegisterType<CachedMediaRepository>().SingleInstance();

            container.RegisterType<CachedItemComposer>()
                  .As<SItemComposer>() // this will override the standard composer
                  .As<CachedItemComposer>() // register as concrete too, so we can clear cache
                  .SingleInstance();
        }
    } 

```

## Clearing the Minq cache ##
Clearing the Minq cache can be achieved by calling the ClearCaches() method on the item composer.
```
    CachedItemComposer cachedItemComposer = DependencyResolver.Current.GetService<CachedItemComposer>();
    cachedItemComposer.ClearCaches();
```
