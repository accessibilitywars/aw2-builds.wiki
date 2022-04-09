# Tools
- Install jekyll using the [Jekyll Quickstart Guide](https://jekyllrb.com/docs/)
- (optional, but recommended) Install [chatr](https://github.com/accessibilitywars/chatr/releases). This command line tool converts a gw2 build template chat code into the required markup for the Accessibility Wars Too site.

# Getting the source

- [Install the gh tool](https://github.com/cli/cli#installation) (or use another git client)
- Clone the aw2-builds repo into a directory of your choice

# Previewing
- In the aw2-builds/docs directory, run `bundle exec jekyll serve` to start a local webserver. Leave it running, it'll monitor all files for changes and rebuild automatically (exception: changes to `_config.yml` require a full restart)
- Visit http://localhost:4000 to see your local version of the site
