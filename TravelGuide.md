


### To start
```
npm start
```
### Todo
1. Fix all errors on the screen
2. Separate the place info and the place selection
3.
### Errors fixed
* Problem: The href attribute is required for an anchor to be keyboard accessible. Provide a valid, navigable address as the href value. If you cannot provide an href, but still need the element to resemble a link, use a button and change it with appropriate styles. 
* Solution: use a div called nav-button instead of an anchor tag  
* Problem: Deploy to heroku. cannot find module '@material-ui/core/styles/MuiThemeProvider'
* Solution: npm install @material-ui/core@next 
* [UI import error solution](https://stackoverflow.com/questions/42397361/reactjs-and-material-ui-library-import-error)
* Problem: unable to right align the img 
* Solution
```
img {
  display: block;
  margin-left: auto;
}

```
### Lessons learned
1. To find out which repo: git remote -v
2. To deploy : git push heroku master
