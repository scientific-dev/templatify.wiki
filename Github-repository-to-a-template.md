# Github repository to a template

So you already have a template in a github repo and you want to convert it into a templatify template. Its very easy

- If you have templatify installed, run `templatify init`.
- If you have not installed, just manually create a `templatify.config.json` in the root directory.

In the config file, input what you normally write over there. The schema and the way of writing the config file is exmplained in the first page. But the only change here comes here is that whatever you enter in the `name` field while downloading the template it will be `reponame/username` as shown at the first wiki page. Using the `name` field will be useful to test your template if it works.