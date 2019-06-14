Although a to letter implementation of Fountain is one of the major goals of Wrap, there are some subtleties where Wrap in Fountain mode doesn't entirely follow the spec or behaves differently from other implementations.

### Slug lines
The official spec doesn't require a space after `INT.`/`EXT`/`EST`/... Wrap does require this, regardless the parsing mode. This is to prevent names like 'Estella' from triggering a slug line.

### End of title page
The spec only states that a title page ends after two empty lines. However, not all lines are valid in a title page, therefore we also assume that the title page has ended when an invalid line is encountered.