## Minimum Viable Product
**1.) You can submit questions `<form> view/submit_question.html`**
**2.) Everyone can view submitted questions `view/questions.html` `view/selected.html`**
**3.) Submitted questions can be answered `view/selected.html`**
**4.) Questions and answers can be commented on `view/selected.html`**

### Skitches
Home page - Phil
`https://github.com/TheIronYard--Orlando/TIY-Upvote/tree/master/specs/home`
Question selected page - Jorge
`https://github.com/TheIronYard--Orlando/TIY-Upvote/tree/master/specs/question`
Questions page - GatorPazz
`https://github.com/TheIronYard--Orlando/TIY-Upvote/tree/master/specs/questions`
Tag page - Sean
`https://github.com/TheIronYard--Orlando/TIY-Upvote/tree/master/specs/tags`

### Release 0.1.0

##### html
**index.html page**
  * Include html framework and basic styling (_index.scss) for header / footer
  * Buttons for additional page views (`views/questions.html`, `views/selected.html`, and `views/submit.html`)
  * Add in angular module with `ng-app`
  * `ng-view` added to `<main>` tags
**view/questions.html**
  * Include html framework and basic styling (_questions.scss) for questions body layout (placeholder mustaches)
  * Plays nice with `index.html` as main body of single-page app
**view/selected.html**
  * Include html framework and basic styling (_selected.scss) for selected question body layout (placeholder mustaches)
  * Plays nice with `index.html` as main body of single-page app
**view/submit.html**
  * Include html framework `<form>` and basic styling (_submit.scss) for submitting question body layout (placeholder mustaches if needed)
  * Plays nice with `index.html` as main body of single-page app

##### css
**main.scss**
  * Remove styling from Yeoman boilerplate not needed
  * import additional style sheets used (`_index.scss`, `_questions.scss`, `_selected.scss`, `_submit.scss`)
  * Consistent use of bootstrap & user styles across pages

##### js
**main.js**
  * Added IIFE
  * Added angular.module
  * Dependencies added for `[ngRoute]` and `[restangular]` within module
  * app.config `$routeProvider` for each each `**/*.html` templateUrl (include controller and controllerAs where necessary)
  * app.config `RestangularProvider.setBaseURL('https://gatorpazz-tiy-upvote.firebaseio.com');`
  * Include main controller (`QuestionsController`)
  * Add `Restangular` as a dependency within controller
  