# Create/Translate a blog post
Good to know: Blog posts are markdown pages

# Different cases

Cases:
* [Translating a blog post](#translating)
* [Creating a blog post](#creating)


<br /><br /><br /><br />


<a name="translating"></a>

## Translating a blog post:
Create a markdown file respecting the orginal date of parution, but translate only the title in file.

Example: `2019-07-12-hello-world.md` -> `2019-07-12-hola-mundo.md`

#### File content:

* Frontmatter:
  <br /> In every page on this website, you need to specify a header containing meta, name frontmatter.
  <br />Here are the required things to do:
  * **Translate title**
  * **Translate short description**
  * **Add you profile as translator** (as described in [Profile Format Specification](ProfileFormat))
* Content:
	<br /> Just translate content. :)

```yaml
---
title: # ORIGINAL TITLE TRANSLATION
date: "2019-07-12T10:00:00.000Z" # KEEP THE ORIGINAL DATE
author: "Username Of Orgininal Translator In Profile Format" # KEEP THE ORIGINAL AUTHOR
translator: # YOUR PROFILE
short: >
  # SHORT DESCRIPTION TRANSLATION
---

CONTENT TRANSLATED
```


#### Example
**original:**
```yaml
---
title: Hello World
date: "2019-07-12T10:00:00.000Z"
author: "Peter<peter@example.com>"
short: >
  This is a very short description sentence
  Wow. So nice.
---

This is my first post on my new fake blog! How exciting!
![Random Picture](https://picsum.photos/500)
```


**translated:**
```yaml
---
title: Hola Mundo
date: "2019-07-12T10:00:00.000Z"
author: "NicolasStr_<peter@example.com>"
translator: "David<david@example.com>"
short: >
  Hola Mundo!
---

Este es mi primer post en mi nuevo blog falso! ¡Que interesante!
![Random Picture](https://picsum.photos/500)
```

<br /><br /><br /><br />


<a name="creating"></a>

## Creating a blog post:
Create a markdown file respecting the following format: `YYYY-MM-DD-MY-TITLE.md`

#### File content:
Here are the required things to add:
```yaml
---
title: # ORIGINAL TITLE TRANSLATION
date: "2019-07-12T10:00:00.000Z" # KEEP THE ORIGINAL DATE
author: # YOUR PROFILE IN PROFILE FORMAT
short: >
  # SHORT DESCRIPTION
---

CONTENT
```
#### Example
```yaml
---
title: Hello World
date: "2019-07-12T10:00:00.000Z"
author: "Peter<peter@example.com>"
short: >
  This is a very short description sentence
  Wow. So nice.
---

This is my first post on my new fake blog! How exciting!
![Random Picture](https://picsum.photos/500)
```