### Configuration

`src/app/assets/config.json` is used when running live compile on the fly.  
Compiled version in Laravel's `/public` requires its own copy of `config.json` right in `/public`.

* On the fly compiled app's config.json should just have `assets/` for assetsPath
* Compiled app config.json in Laravel's `/public` root should have e.g. `webcourses/assets/`

#### Problem diagnosing

configService applies assetsImage() to generate paths that work on local dev and remotes. When assetsPath is mis-configured, images will not show.
