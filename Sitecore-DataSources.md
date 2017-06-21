You can access Sitecore DataSources via properties available in `SRendering`.

To use, inject `SRendering` into your controllers in the same manner as `SContext` or `SRequest` and then make use of e.g. `ListModel model = _rendering.DataItem.ToType<ListModel>();`