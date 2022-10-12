# Intro
  
_**Updated October 12, 2022**_  

## config.json at localhost:4200 (Angular compile in watch mode)  

When running Angular compile in watch mode, files are generated into `/public/webcourses` and it's that directory's `config.json` that is loaded when accessing the front-end via the default `localhost:4200`. `/public/webcourses/config.json` is updated with every recompile, based on its source file at `/resources/frontend/webcourses/src/config.json` - edit the source file for the changes to survive subsequent recompiles.  

Running in watch mode utilises ng CLI's `--proxy-config`, which loads `/resources/frontend/webcourses/src/proxy.conf.json`. This can make it seem like the api object definitions in `config.json` are ignored, or come from elsewhere.

Because the `json-serverless` API relies on key values in the api object for proxying, only change it if you're also changing `/resources/frontend/webcourses/src/routes.json` and/or `/resources/frontend/webcourses/src/db.json`.  

  
 
## config.json at local.webcourses
  
The compiled Angular app uses `public/config.json`. It's never auto-updated, and you need to do so manually if your updated Angular code relies on changes to `/resources/frontend/webcourses/src/config.json`.

