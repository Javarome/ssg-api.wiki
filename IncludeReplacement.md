This allows to replace some content pattern in the `context.inputFile`
by the content of some file in the `context.outputFile`.

This is typically used to include header and footer in files for instance.

_Because it inserts contents whose parts can themselves be replaced by further replacements,
this is the kind of replacements you want to put first in the list._

## Implementations

Currently, the only predefined include replacement is the [SsiIncludeReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiIncludeReplaceCommand.ts) replaces a SSI #include directive with the specified file contents,
which mimics the SSI include tag:

```
<!-- #include virtual="myFileName" -->
```

by the contents of the `myFileName` file, whose path is relative to content root.
