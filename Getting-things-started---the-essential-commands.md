## first installation
* fork repository
* clone it to local
* create database (perhaps we can put a basic database dump without personal user data in the repository for easy setup of a small NANU clone without legal problems)
* copy .env.example to .env file and adjust settings
* copy auth.json.example to auth.json and adjust settings
* run `composer install` in root (install dependencies)
* run `npm install` in root (install dependencies)
* run `composer install` in theme "nanu" (install dependencies)
* run `npm install` in theme "nanu" (install dependencies)
* run `npm run dev` in theme "nanu" (generate assets for the first time)

(There should be an setup command like `npm run setup`)

## local development
* run `npm run watch` in theme "nanu" to start live reloading
* run `npm run dev` in theme "nanu" to generate assets in dev modus without watching for changes
* run `npm run prod` in theme "nanu" to generate assets in production mode - this will eg. cause stronger optimisations
