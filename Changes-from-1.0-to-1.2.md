There have been many changes between Singularity 1.0 and 1.2, mainly changing how we work with global variables. Sass 3.3 allows for better global variables using source maps. There is a full and continuing list of changes within the [Changelog](https://github.com/Team-Sass/Singularity/blob/1.x.x/CHANGELOG.md), but here is a list of important changes.

## Global Variables

Instead of setting variables directly, we will use the mixin 'sgs-change' to alter all global variables.

```scss
// Singularity 1.0 
$mobile-first: true;

// Singularity 1.2
@include sgs-change('mobile first', true);
```

This is required to avoid global namespacing issues, so Singularity does not conflict with other Sass extensions. 

## Bower

