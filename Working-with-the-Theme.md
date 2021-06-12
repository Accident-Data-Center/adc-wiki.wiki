# Here we list all of things you need to know to work with the sites theme
Current theme is adc_bootstrap.  It is a subtheme of bootstrap drupal (theme) project.  

## Working with Stylesheets
- The site loads one stylesheet from the theme `/css/styles.css`
  - This is (and should stay) a compressed file.
- Work is done using SASS
- There are multiple SASS files to work with, however /custom-sass/styles.scss is the file where all custom edits have been going in.  This will probably not change until Drupal 8
- Programs installed on server
 - Compass & Grunt.  You should never use Compass as by default it does not compress the `/css/styles.css`
- on the server you should run `grunt watch` to watch files or `grunt compass` to just build a new `/css/styles.css`
