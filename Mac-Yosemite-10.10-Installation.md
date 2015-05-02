Installation from Scratch in Yosemite 10.10. 

1. Clone this repo.
2. cd into the directory and run 

`sudo npm install`

3. Make sure sass is installed 

`sass -v ` 

3.1 If sass is not installed, install sass. 

`sudo gem install sass`

4. Run gulp and it will pull in all dependencies and compile.


***

**Troubleshooting: **

1. If you get the following error: 

`gulp-notify: [Error running Gulp] Error: spawn sass ENOENT`

This fixed it for me: 

`npm install --save-dev gulp-ruby-sass`

2. If you get this error: 

ReferenceError: ruby is not defined
    at Gulp.<anonymous> (/......./gulpfile.js:22:17)

This fixed it for me: 

2.1 Replace the gulp.task('css ... in the gulpfile.js for this one: 

`gulp.task('sass', function () {`
    `return sass(config.sassPath + '/style.scss', { style: 'compressed',`
             `loadPath: [`
                 `'./resources/sass',`
                 `config.bowerDir + '/bootstrap-sass-official/assets/stylesheets',`
                 `config.bowerDir + '/fontawesome/scss',`
             `]})`
        `.on('error', function (err) {`
            `console.error('Error!', err.message);`
        `})`
        `.pipe(gulp.dest('./public/css'));`
`});`

2.2 Replace the css task reference 

`// Rerun the task when a file changes`
 `gulp.task('watch', function() {`
     `gulp.watch(config.sassPath + '/**/*.scss', ['sass']); `
`});`

  `gulp.task('default', ['bower', 'icons', 'sass']);`

Reference: https://github.com/sindresorhus/gulp-ruby-sass