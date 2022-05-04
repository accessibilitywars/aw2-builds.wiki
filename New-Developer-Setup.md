# Tools
- Install jekyll using the [Jekyll Quickstart Guide](https://jekyllrb.com/docs/)
- Install nodejs. The [LTS Version](https://nodejs.org/en/download/) is recommended.
- (optional, but recommended) Download [chatr](https://github.com/accessibilitywars/chatr/releases). This command line tool converts a gw2 build template chat code into the required markup for the Accessibility Wars Too site.
- (optional, but recommended) Install npm dependencies: For this simply run `npm install` in the `aw2-builds/docs` directory. 

# Getting the source

- [Install the gh tool](https://github.com/cli/cli#installation) (or use another git client)
- Clone the aw2-builds repo into a directory of your choice

# Previewing
- In the `aw2-builds/docs` directory, run `bundle exec jekyll serve` to start a local webserver. Leave it running, it'll monitor all files for changes and rebuild automatically (exception: changes to `_config.yml` require a full restart)
- To rebuild the changes from the files in the `aw2-builds/docs/src` directory, you also need to run `npm run start-webpack` in the `aw2-builds/docs` directory. 
- Visit http://localhost:4000 to see your local version of the site

# NOTE
Don't manually change anything in the `aw2-builds/assets/js/dist` directory. All changes to it will be lost when publishing the website. Use `aw2-builds/docs/src` directory instead.