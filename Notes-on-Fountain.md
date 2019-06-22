Although a to letter implementation of Fountain is one of the major goals of Wrap, there are some subtleties where Wrap in Fountain mode behaves differently from other implementations.

### End of title page
The spec only states that a title page ends after two empty lines. However, not all lines are valid in a title page, therefore we also assume that the title page has ended when an invalid line is encountered.