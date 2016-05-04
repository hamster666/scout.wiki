## Process 

- Set up git repo
- Scaffold angular project with yeoman for speedy project setup
- Setup Foursquare app
- Research type of foursquare request needed - “explore“
- Research making “userless” requests to foursquare API
- Get a return via ajax request in app
- Add a custom scss sheet and make it look ~~beautiful~~ less ugly
- Research maps to use with foursquare
- Add leaflet directive for map http://angular-ui.github.io/ui-leaflet/#!/
- Add map into dom (using examples for guidance - http://angular-ui.github.io/ui-leaflet/#!/examples/simple-map)
- Update central position on map depending on API return
- Add basic required validation to form
- Add markers to show venues on map
- Add labels to markers on map
- Q. When to use “this” over $scope?
- Revert to “this” with "controller as". Seems tidier. Easy to see what’s being exposed in view. Don’t need to inject scope
- Get test scripts working with simple test
- Add error message for no results
- Create factory for http request to format data
- Add simple tests 

## Next steps 
- Loader for slow response
- Look at performance
- Option to choose what you’re searching for eg pizza or other things
- Use reverse proxy to hide client key
- Highlight clicked marker venue in list
- Tidy up venue object more in factory

## Reasoning for Angular
- Quick app dev 
- Two way data binding
- Learning opportunity for current work project

## Conclusion 
- Angular a bit verbose for this 
- In hindsight would have preferred to use Vue.js

## Further research 
- when to use $scope and when to use ‘this’? - settled on 'this' for reasons above but need to read more
- Semantics and accessibility in angular projects


