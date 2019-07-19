
# File Structure
# Remember, all files are made in content folder. In this wiki, we will only refer to content folder.

## :arrow_forward: `assets`
This is the folder, where datas like images, ico, txt files must be stored.
**You have to respect subfolders correctly to classify correctly assets.**

:warning: This is not a static files, just a folder made for reference. If you don't import files here in your markdown/page, they would never be compiled.
All assets here are optimized.

## :arrow_forward: `i18n`
This the folder where content are being stored. All contents in this folder are being disposed as translations.
### :arrow_forward: `i18n/languages.yml`
YML File with an array containg language describing objects.
Type: 
```yaml
- tag: en  # Char[2]: Two chars ISO Code of language (this languages folder has to be same name)
  name: English # String: Beautiful name of language
  completed:  1 # Completion Stage (1(bad) to 3(good))
```
### :arrow_forward: `i18n/{isoCode: Char[2]}`
From now, we use `language` as alias for `i18n/{isoCode: Char[2]}` folder.
#### :arrow_forward: `language/`


## :arrow_forward: `404.md`
**"404 Not Found" page**


## :arrow_forward: `mdTemplate.md`
**Disabled sample model page to copy/paste**