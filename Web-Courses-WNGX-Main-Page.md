### Introduction

Angular source files are in `/resources/frontend/webcourses`.  
Compiled version is in `/public/webcourses`. After first compilation, copy `/public/webcourses/assets/config.default.json` into `/public/config.json`.


***


### Configuration

`src/app/assets/config.json` is used when running live compile on the fly.  
Compiled version in Laravel's `/public` requires its own copy of `config.json` right in `/public`.

* On the fly compiled app's config.json should just have `assets/` for assetsPath
* Compiled app config.json in Laravel's `/public` root should have e.g. `webcourses/assets/`

#### Problem diagnosing

[config.service](https://github.com/eclectic-bytech/webcourses-ngx-v4/blob/fd44f75131090b18a7066de558720f116aae02b7/resources/frontend/webcourses/src/app/core/services/config/config.service.ts) applies [assetsImage()](https://github.com/eclectic-bytech/webcourses-ngx-v4/blob/fd44f75131090b18a7066de558720f116aae02b7/resources/frontend/webcourses/src/app/core/services/config/config.service.ts#L43) to generate paths that work on local dev and remotes. When assetsPath is mis-configured, images will not show.
