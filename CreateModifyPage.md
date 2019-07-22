# Create/Modify a page
Good to know: Pages are made with Markdown


## Creation/Modification
Nothing easier than this.
<br />Just create a page with the following name template: `my-page-name.md`
### Frontmatter

Frontmatter is a required part in each page file.
It declares meta needed for compilation state.
It starts with `---`, end with `---` and should be placed on top of file
* **title `required`**: 
	<br />Type: `String`
	<br />Title of the page in the appropriated language
<br /><br />
* **redirectFrom**: 
	<br />Type: `Array`
	<br />Array of links where this page should be redirected from. Pay attention that if you're setting same urls on different files, the compilation would throw an error
    <br />
    <br />**Important Note:** By default, pages links are created corresponding to thei relative paths with the language folder.
    <br />Example: `content/i18n/en/docs/language/detailed-rules/name-qualification-syntax.md`
    <br />Will point to: `en/docs/language/detailed-rules/name-qualification-syntax.html`
    <br /><br />
* **disable**: 
	<br />Type: `Boolean`
	<br />Disabled = page will not be rendered during compilation
### Content
Just add the content as Markdown you want right after the `---` of the frontmatter. 
Everything here will parsed to HTML.

__Important notes :__
- Every line in code block should begin with 7 consecutive spaces to be correctly syntax colored
- Markdown uses '_' (underscore) character to delimit italic parts. To display the character, you have to escape it with '\\' (backslash)

## Finally
```yaml
---
title: This is my page
redirectFrom:
  - /myInterestingPage
---

### This my page. 
Wow, isnt' it interesting ?
```