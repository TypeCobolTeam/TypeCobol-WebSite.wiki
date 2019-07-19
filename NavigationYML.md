# `navigation.yml`
Side Navigation setting file

## Type
```typescript
type NavigationFile = Navigation[]

type Navigation = RequireAtLeastOne<
  NavigationBasics,
  "group" | "item" | "divider"

interface NavigationBasics {
  color?: any
  textColor?: any
  group?: string
  items?: Navigation[]
  item?: string
  href?: string
  icon?: string
  iconColor?: any
  divider?: string
}
```
See [ant.design icon list](https://ant.design/components/icon/) for a list of accepted icons

### Divider
**Required:** `divider`
```yaml
- divider: My Divider
```

### Group
**Required:** `group`, `items`
```yaml
- group: In a nutshell
  items:
    # array of item[] see example
```

### Item
**Required:** `item`, `href`
```yaml
- item: Nice Item
  href: language/my-nice-item.html
  icon: box-plot
  textColor: "yellow"
  iconColor: "blue"
```
or
```yaml
- item: Nice Item
  href: language/my-nice-item.html
  icon: box-plot
  color: "yellow"
```
or
```yaml
- item: Nice Item
  href: language/my-nice-item.html
  icon: box-plot
```
or
```yaml
- item: Nice Item
  href: language/my-nice-item.html
```


## Full Example
```yaml
- item: Welcome
  href: /
- group: Introduction
  items:
    - item: License
      href: introduction/license.html
    - item: Roadmap
      href: introduction/roadmap.html
    - item: FAQ
      href: introduction/faq.html
    - item: Limitations of our Cobol parser
      href: introduction/limitations.html
- divider: TypeCobol language
- group: In a nutshell
  items:
    - item: Types
      href: language/nutshell/types.html
    - item: Type samples
      href: language/nutshell/type-samples.html
    - item: Procedures & Functions
      href: language/nutshell/procedures-and-functions.html
- group: TypeCobol concepts
  items:
    - item: Types
      href: language/concepts/types/
    - item: Boolean Type
      href: language/concepts/types/boolean.html
    - item: Date Type
      href: language/concepts/types/date.html
    - item: ":: operator"
      href: language/concepts/name-qualification.html
    - item: Procedures & Functions
      href: language/concepts/procedures-and-functions.html
    - item: Namespaces
      href: language/concepts/namespaces.html
    - item: Error
      href: language/concepts/errors.html
- group: Detailed Rules
  items:
    - item: Introduction
      href: language/detailed-rules/
    - item: TYPE & TYPEDEF clauses
      href: language/detailed-rules/type-typedef-clauses.html
    - item: UNSAFE clause
      href: language/detailed-rules/unsafe-clause.html
    - item: ":: Operator"
      href: language/detailed-rules/name-qualification-syntax.html
```