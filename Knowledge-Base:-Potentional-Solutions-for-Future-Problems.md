### Plugins

- Co Authors: https://wordpress.org/plugins/co-authors-plus/

### Repo Management / Composer Setup

- activate plugins depending on environment: https://github.com/PrimeTimeCode/wp-plugin-activation-manifest

- Download Language Files via Composer
https://github.com/inpsyde/wp-translation-downloader

- generate .env from wp-cli (so could be part of a script): https://github.com/aaemnnosttv/wp-cli-dotenv-command

- If WordPlate ever is not flexible/strong enough for us
https://github.com/wecodemore/wpstarter/tree/version-3
WP Starter 3 is another setup to manage plugins etc. as composer dependencies. Other than WordPlate WP Starter is itself a flexible composer dependency. It is much less opinionated and more flexible. But sometimes a clear oppinion is easier than freedom and WP Starter 3 is still unstable. InpsyDe are using WP Starter. 

- Hardcode Settings or tightening our process of fresh install: https://ithemes.com/how-to-hardcode-the-wordpress-setup-process/  
The idea: creating a theme that contains a couple of "update_options" and "delete_post" etc. functions and - as its last will - changes the theme to the intended theme. That way, there can be basic clean up activites (deleting placeholder content etc) done - or this could be a way to ship hardcoded options that are forced by activating the theme (and landing back to the intended theme) - shit might also be done by a plugin with versioned options updates. 

- automatic syncing tailwind colors to block editor colors: https://github.com/roots/palette-webpack-plugin (maybe just duplicating color values once is actually good enough ...)

### Performance / Caching / Speed

- Speed up translation through caching translations (mo file content)
https://github.com/inpsyde/translation-cache

### Editing

- Faster cross linking with #hashtag and @at referencing: https://github.com/rtCamp/mention-links

### Content handling

- Make it possible to edit CPT Archive pages like a pot
https://github.com/inpsyde/CptArchives

### Extended WordPress Core Functions

- Remove Action / Filter that are hard/not possible to remove normally
https://github.com/inpsyde/objects-hooks-remover

### Privacy

- Deleting personal data https://github.com/10up/wp-hammer or https://github.com/nullvariable/wpcli-gdpr-sanitizer or framework agnostic: https://github.com/arrilot/data-anonymization
- Local Avatar instead of Gravatar (also Performance) https://github.com/10up/simple-local-avatars

### Measure Site Performance
- https://www.sitespeed.io/ (open source tools)


### Componente Library and HTML-Snippits Best Practise

- https://baseline.10up.com/ (partly including direct WP solution, A11Y considerations)
- https://inclusive-components.design/ (great author, worth reading)
- https://scottaohara.github.io/accessible_components/ 
- https://frend.co/

### Advanced WP / PHP Debugging

- some helper functions that sounds nice: https://github.com/aaemnnosttv/dev-debug
