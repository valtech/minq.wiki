Clearing the MINQ cache can be achieved by calling the ClearCaches() method on the item composer.
```
    CachedItemComposer cachedItemComposer = DependencyResolver.Current.GetService<CachedItemComposer>();
    cachedItemComposer.ClearCaches();
```