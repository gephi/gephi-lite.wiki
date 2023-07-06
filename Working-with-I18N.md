# Working with I18N

We use `react-i18n` to handle text translation is the application.
Locale files are under the directory `src/locales`.


## Locale file

`en.json` is the main local file. When you dev you can directly add your keys in it.

If you forgot to add your keys, you can run `npm run translations-scan`.
This will add all the missing keys in the `en.json`

## Weblate integration

We use weblate to manage the tanslation of Gephi-lite : https://hosted.weblate.org/projects/gephi/gephi-lite
Weblate has a direct access to the repository, and when a new key is added to the `en.json` file, it will discovered. 

If a translation is added or changed on the weblate interface,  you have to commit it on the weblate interface, and then to push it.
This will create a commit on the `weblate-i18n` branch of `gephi-lite` and create a pull request. 


