## File locations
* On Windows: Next to the app executable
* On Linux: `$Home/.config/Tweelectron/settings.json`

## Settings

| Key | Type | Default | Description |
| --- | --- | :---: | --- |
| useTor | boolean | `null` | Whether to use tor or not. Gets set based on user input on first start |
| useRoundPics | boolean | `false` | Whether profile pictures should be round or not |
| theme | integer | `0` | Controls which theme gets applied |
| width | integer | `1336` | The width of the main window |
| height | integer | `720` | The height of the main window |
| useCustomProxy | boolean | `false` | Whether to use the proxy defined in `customProxy` or not |
| customProxy | string | `'foopy:80'` | The proxy to use if `useCustomProxy` is set to `true` |
| openInTor | boolean | `false` | Whether links should be opened in Tor Browser |
| torBrowserExe | string | `null` | Full path to Tor Browser executable used when `openInTor` is set to `true` |
| logLevel | integer | `0` | Controls how verbose the log will be |

## Additional Notes
* It is not recommended to edit the file directly. Use the in-app settings instead.
* `useCustomProxy` has priority over `useTor`