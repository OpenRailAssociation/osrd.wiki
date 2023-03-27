# Refacto redux store

## Nicolas thoughts

We should separate store along applications separation. Simply reflect tree structure inside front store, as a best effort, when it's possible and useful.
So today the following tree structure: 

```
reducers/

  common/
    All that is common to the whole project (fullscreen, dark modes, global user preferences for interface cosmetics), all that is general (main, etc.).

  applications/
    operationalStudies/
    stdcm/
    editor/
    map/
```

**Very important**: no dependency of store's variables from one application to another, a set of reducers linked to an application must be used only by this application.
In case of a same component used by two applications or more (infra selector by example), component could have a way to be called knowing which store's variable/reducer it has to use.


