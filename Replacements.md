ContentStep replacements are classes implementing the [`ReplaceCommand`](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/ReplaceCommand.ts) interface,
so **you can define your own replacements**.

A number predefined replace commands are also available:

- Abstract classes mutualize the basics of different replacement techniques:
    - [RegexReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/RegexReplaceCommand.ts) runs a [RegexReplacer](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/RegexReplacer.ts) as long it changes the contents of the current file.
    - [DomReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/DomReplaceCommand.ts) runs a [DomReplacer](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/DomReplacer.ts) on all nodes matched by a DOM selector.
    - [HtAccessReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/htaccess/HtAccessReplaceCommand.ts) replaces sections of an `.htaccess` file.
- Concrete classes specialize those techniques to achieve concrete goals, such as:
    - ~~[HtmlTagReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/tag/HtmlTagReplaceCommand.ts) replaces HTML tags using Regexes (use DOM version instead if you have inner tags).~~
    - ~~[ClassRegexReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/class/ClassRegexReplaceCommand.ts) replaces HTML tags bearing a specific class using Regexes (use DOM version instead if you have inner tags).~~
    - [SsiLastModifiedReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiLastModifiedReplaceCommand.ts) replaces a SSI last-modified directive with the input file's last modified date.
    - [SsiIncludeReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiIncludeReplaceCommand.ts) replaces a SSI #include directive with the specified file contents.
    - [SsiIfReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiIfReplaceCommand.ts) replaces a SSI #if directive with some content or another, depending on the truthyness of the expression.
    - [StringEchoVarReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/StringEchoVarReplaceCommand.ts) replaces variables expressed as template literals (`${varName}`) in the input files.
    - [SsiSetVarCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiSetVarCommand.ts) sets a context variable from the template (which can be checked by the `SsiIfReplaceCommand` or displayed by the `SsiEchoVarCommand`).
    - [SsiEchoVarCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiEchoVarCommand.ts)

and others in the repository (you'll find a number of [SSI](https://fr.wikipedia.org/wiki/Server_Side_Includes) ones because RR0 used to rely on them).

- For instance:

```ts 
const contentConfigs: ContentStepConfig[] = [
  {  // A content config that converts .htaccess to netlify.toml format
    roots: [".htaccess"],
    replacements: [new HtAccessToNetlifyConfigReplaceCommand("https://rr0.org/")],
    getOutputFile(context: SsgContext): SsgFile {
      return SsgFile.readOrNew(context, "netlify.toml", "utf-8")
    }
  },
  {  // A content config that replaces parts in roots
    roots: ["index.html", "404.html", "pages/**/*.html"],
    replacements: [
      new SsiIncludeReplaceCommand(),
      new TitleReplaceCommand(),
      new StringEchoVarReplaceCommand("mail"),
      new AngularExpressionReplaceCommand(),
      new SsiEchoVarReplaceCommand("copyright"),
      new SsiIfReplaceCommand(),
      new SsiSetVarReplaceCommand("title", (match: string, ...args: any[]) => `<title>${args[0]}</title>`),
      new SsiLastModifiedReplaceCommand(context.time.options),
      new AuthorReplaceCommand(),
      new HtmlTagReplaceCommand("time", new MyTimeReplacerFactory()),
      new ClassRegexReplaceCommand("people", new MyPeopleClassReplacerFactory()),
      new ClassRegexReplaceCommand("part(.?)", new MyPartXReplacerFactory()),
      new LinkReplaceCommand(),
      new AnchorReplaceCommand("https://my.base.url/")
    ],
    getOutputFile(context: SsgContext): SsgFile {
      return context.inputFile  // Under output root, I don't want to change the file path.
    }
  }
]

new Ssg(config)
  .add(new ContentStep(contentConfigs, outputFunc))
  .start(context)   // Start the generation
  .then(result => console.log("Completed", result))
  .catch(err => console.error(err, context.inputFile.name, "=>", context.outputFile.name))
```
