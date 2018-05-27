If you're considering adding a plugin to Extflix theres a certain set of criteria you need to follow.

<span style="color:red"> **NOTE** YOU MUST KEEP YOUR FILE UNANIMOUS WITH `scripts.json` </span>

## plugin.js/plugin.css

To begin with you need place a plugin inside of the `/scripts` folder, it needs to be either of the type `.css` or `.js` in order to inserted via Extflix. 

## scripts.json

You also need to add a description, name, type, etc, to the scripts.json, and example of one of these looks like the following..

```json
    "name_goes_here": {

        "name": "Name Goes Here",
        "description": "This is a description of a plugin that can be used",
        "type": "text/switch",
        "file": "name_goes_here.js/name_goes_here.css",
        "author": "Your Username",
        "spec"": "user_select/video_player/browse"

    },
```

The specs of the `scripts.json` needs to contain the following

| Spec          | Type                                     | Description  |
| ------------- |:----------------------------------------:|:------------ |
| `name`        | String                                   | A name for the plugin to be shown on the settings page. |
| `description` | String                                   | A description for the plugin to be shown on the settings page. |
| `type`        | String (text/switch)                     | A type of setting for the plugin, |
|               |                                          | `switch` makes a checkbox that can be a `boolean`, either true or false. 
|               |                                          | `text` makes a textbox that can be a `string`, of any value.
| `file`        | String                                   | A file in which the code from will be injected.
|               |                                          | `file.js` injects Javascript.
|               |                                          | `file.css` injects CSS.
| `author`      | String                                   | A string in which we attribute the author to.
| `spec`        | String (user_select/video_player/browse) | A string in which defines where we inject the script to |
|               |                                          | `user_select` applies when the user loads Netflix & needs to select an account to use. 
|               |                                          | `video_player` applies to just that, the video player in which the Netflix uses.
|               |                                          | `browse` applies to the browse page as the user attempts to locate what series they'd like to watch.