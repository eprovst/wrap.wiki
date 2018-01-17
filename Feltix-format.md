By default Feltix uses standard [Fountain](https://www.fountain.io/), however when you use the file extension `.feltix` or `.ftx` it parses your script using the Feltix Extensions:

### Changing language:
The language mode, is set by a tag in the title page eg.
- `Language: French`

(See [[languages|Languages]] for the standardized translations).

**Every language mode should support the English notation for all elements save for `Scene`, `ACT` and `END OF ACT`**.

For simplicity's sake the following is in English.

### Acts:
Begin with `ACT`.  
Can be forced by using a `%` sign at the start of the line.

### End of acts:
Starts with `END OF ACT`.  
Can be forced by using `%!` at the start of the line.

> **Note:**  
> This was `%/` in an earlier version, if you wrote your script using this
> tag, please update to the most recent hotfix.

### Scene:
A slug line can now also begin with `Scene`.

### Names can now start with `Mc` or `Mac` without having to use `@`:
Eg.
- `McADAMS`
- `MacGREGOR`