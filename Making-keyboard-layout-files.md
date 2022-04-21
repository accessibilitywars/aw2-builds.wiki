_!! THIS IS AN UPCOMING FEATURE !!_

## Preparation
1. copy `docs\assets\js\keyboard-layout-template.js` and rename it to the layout e.g. `docs\assets\js\keyboard-layout-de.js`
2. adjust the key of line 4 of the new file `window.aw2KeyboardLayouts.us = {`. replace 'us' with a code that is not yet used.
3. add the layout file to the `footer_scripts` section of `docs\_config.yml`
4. add the layout to the options of `aw2-keyboard-layout`-select in `docs\_pages\key-bind-mapping.html` e.g. `<option value="de">German [QWERTZ]</option>`

## Adjusting the mapping
1. Open https://keycode.info/for/enter
2. On that website press every key on your keyboard
3. the field `event.code` will show the technical name of the key pressed.
4. Search in your layout file for the technical name of the key (e.g. `"Backquote":`).
5. Write the Symbol shown on your keyboard in doubleqoutes (`".."`) after the colon (e.g. `"Backquote": "^"`).
6. Repeat steps 2-5 until you covered all keys of your keyboard.

