# Remember, all files are made in content folder. In this wiki, we will only refer to content folder.

### :file_folder: `assets/`
This is the folder, where datas like images, ico, txt files must be stored.
**You have to respect subfolders correctly to classify correctly assets.**

:warning: This is not a static files, just a folder made for reference. If you don't import files here in your markdown/page, they would never be compiled.
All assets here are optimized.

### :file_folder: `i18n/`
This the folder where content are being stored. All contents in this folder are being disposed as translations.
* :page_facing_up: `languages.yml`
  <br />YML File with an array containg language describing objects.
  <br />Type: 
  ```yaml
  - tag: en  # Char[2]: ISO Code (should equals folder name)
    name: English # String: Beautiful name of language
    completed:  1 # Completion Stage (1(bad) to 3(good))
  ```
* :file_folder: `{isoCode: Char[2]}/` as `language` <br />This is the folder containg all pages and configuration **per language as `isoCode: Char[2]`**
	* :page_facing_up: `language/navbar.yml`
		<br />YML File with an array containg **navigation items' objects**.
		<br />See [`navbar.yml` configuration](NavbarYML) for documentation about this file
	* :page_facing_up: `language/blog.yml`
		<br />YML File with an object containg **translations for blog pages**.
		<br />See [`blog.yml` configuration](BlogYML) for documentation about this file
	* :file_folder: `language/blog/`
		<br />File folder where blog posts are stored.
		<br />See [add a blog post](CreateTranslateBlogPost) for documentation about how to create a blog post
	* :file_folder: `language/community/`
		<br />File folder where community pages are stored.
        * :page_facing_up: `language/community/{**/**/}page.md`
        	<br />Community page.
			<br />See [Create/Modify a Page](CreateModifyPage) for documentation about how to create a page
        * :page_facing_up: `language/community/navigation.yml`
        	<br />YML File with an object containg **navigation for community pages**.
			<br />See [`navigation.yml` configuration](NavigationYML) for documentation about this file
	* :file_folder: `language/docs/`
		<br />File folder where documentation pages are stored.
        * :page_facing_up: `language/docs/{**/**/}page.md`
        	<br />Documentation page.
			<br />See [Create/Modify a Page](CreateModifyPage) for documentation about how to create a page
        * :page_facing_up: `language/docs/navigation.yml`
        	<br />YML File with an object containg **navigation for documentation pages**.
			<br />See [`navigation.yml` configuration](NavigationYML) for documentation about this file

### :page_facing_up:`404.md`
"404 Not Found" page


### :page_facing_up:`mdTemplate.md`
Disabled sample model page to copy/paste