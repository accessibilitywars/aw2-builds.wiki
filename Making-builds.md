Full instructions are pending, but for now, copy an existing build .md file (they are found in the _posts directory) and edit as needed.

The post's filename matters. The date in the filename is in YYYY-MM-DD format. If this build is based off of another published build elsewhere, please use _that_ build's published date (e.g. youtube video posting date). If publish date is not available, use the current date. This affects sorting on the build listing page.

Note that if you date the build file in the future, it will not show up _until that date_ (there's a jekyll option to show ahead of time). I'm not sure if we'll ever need this option, but it's available.

## How to use Skill key bindings in a build

* To enable users to use customized key-bindings when reading your build, you should use a special snippet to include the skill
```
<span data-aw2-key="F5" data-aw2-skill="42944"></span>
```
* You need to enter the key that  is present in the [default keyboard-layout for gw2](https://wiki.guildwars2.com/wiki/Options#Control_Options) and the API key of the skill (ID can be found on the gw2 wiki, or by using the [tool by berdandy](https://github.com/berdandy/gw2search) using the `-s` option).
