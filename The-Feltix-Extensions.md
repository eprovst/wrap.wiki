By default Feltix uses standard [Fountain](https://www.fountain.io/), however when you use the file extension `.feltix` or `.ftx` it parses your script using the Feltix Extensions:

### Language modes:
Language mode, defined by a tag in the title page eg.
- `Language: French`

(See [[languages|Language-modes]] for the standardized translations).

**Every language mode should support the English notation for all elements save for *Acts* and *End of acts***.

For simplicity's sake the following is for the English mode.

### Acts:
Begin with `ACT`.  
Can be forced by using a `%` sign at the start of the line.

### End of acts:
Starts with `END OF ACT`.  
Can be forced by using `%/` at the start of the line, will become `%!` in a future version.

### Scene:
A slug line can now also begin with `Scene`.

### Names can now start with `Mc` or `Mac` without having to use `@`:
Eg.
- `McADAMS`
- `MacGREGOR`