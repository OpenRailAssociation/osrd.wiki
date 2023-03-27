# Refacto redux store

## Nicolas thoughts

We should separate store along applications separation. Simply reflect tree structure inside front store, as a best effort, when it's possible and useful.
So today the following tree structure: 
```
main/
  All that is common to the whole project (fullscreen, dark modes, global user preferences for interface cosmetics), all that is **general**.
applications/
  operationalStudies/
  stdcm/
  editor/
```




