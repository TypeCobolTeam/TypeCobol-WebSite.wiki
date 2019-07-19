# NPM Scripts

Scripts are defined in `package.json` file.

You can run scripts using NPM: `npm run SCRIPTNAME`
<br />If you wan't to specify options: `npm run SCRIPTNAME -- OPTIONS`
<br />(example: `npm run SCRIPTNAME -- -f true -v false`)

## Available Scripts
* **clean**: Clean the .cache and public directories
* **build**: Build the site to public folder
* **serve**: Acts like a web server. Serve public folder
* **zip**: Create the custom zip file (EI Spec)
* **develop**: Run develop mode. Auto refresh and reload website and content
* **eslint**: Check for linting errors in directory
* **test**: Run tests.



## Netlify Build Scripts
These scripts have been created only be run by CI @ Netlify
* **netlify:production**: Netlify production command (test+zip+clean+build).
* **netlify:default**: Netlify production command (test+build).