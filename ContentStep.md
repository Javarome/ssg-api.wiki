A [ContentStep](https://github.com/Javarome/ssg-api/blob/main/src/step/content/ContentStep.ts) is parameterized by its `ContentStepConfig`s.
Each of these configs specifies how the ContentStep will:

1. gather each file from its specified `roots`.
2. execute its [[Replacements]] on each of them, until the file doesn't change anymore.
3. saves the modified file contents in according to its `outputSpec`.
