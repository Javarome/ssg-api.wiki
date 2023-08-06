[[ContentStep]] replacements are commands that are executed on the contents of a file.

A number predefined replacements commands are available:

- [SsiLastModifiedReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiLastModifiedReplaceCommand.ts) replaces a SSI last-modified directive with the input file's last modified date.
- [[IncludeReplacement]] to replace some content pattern with some file contents.
- [SsiIfReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiIfReplaceCommand.ts) replaces a SSI #if directive with some content or another, depending on the truthyness of the expression.
- [StringEchoVarReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/StringEchoVarReplaceCommand.ts) replaces variables expressed as template literals (`${varName}`) in the input files.
- [SsiSetVarCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiSetVarCommand.ts) sets a context variable from the template (which can be checked by the `SsiIfReplaceCommand` or displayed by the `SsiEchoVarCommand`).
- [SsiEchoVarCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/ssi/SsiEchoVarCommand.ts)
- ~~[HtmlTagReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/tag/HtmlTagReplaceCommand.ts) replaces HTML tags using Regexes (use DOM version instead if you have inner tags).~~
- ~~[ClassRegexReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/html/class/ClassRegexReplaceCommand.ts) replaces HTML tags bearing a specific class using Regexes (use DOM version instead if you have inner tags).~~

and others in the repository (you'll find a number of [SSI](https://fr.wikipedia.org/wiki/Server_Side_Includes) commands because RR0 used to rely on them).

To use such replacement commands, just provide instances of them to a configuration of your `ContentStep`. 
Your need a `ContentConfig` for each set of files your want apply the same replacements to. So you'll probably only need only one, but here is a general example of using 2 content step configs:

```ts 
const contentStepConfig1 = {  // First content config is about writing a netlify.toml file which as generated from the contents of an .htaccess file
  roots: [".htaccess"],
  replacements: [new HtAccessToNetlifyConfigReplaceCommand("https://rr0.org/")],
  getOutputFile(context: SsgContext): SsgFile {
    return SsgFile.readOrNew(context, "netlify.toml", "utf-8")
  }
}

const contentStepConfig2 = {  // Second content config is about issuing a series of replacements on all HTML pages + index + 404 file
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

// All the configurations for my contents step
const contentConfigs: ContentStepConfig[] = [contentStepConfig2, contentStepConfig2]

const myContentStep = new ContentStep(contentConfigs, outputFunc);

// The generation itself
new Ssg(config)
  .add(myContentStep) // The only step in this example is content replacements
  .start(context)     // Start the generation
  .then(result => console.log("Completed", result))
  .catch(err => console.error(err, context.inputFile.name, "=>", context.outputFile.name))
```

Those commands will be executed sequentially (so that each replacement can build upon previous replacements) on the contents of each file handled by the `ContentStep`.

# Custom

Since a command is just a class implementing the [`ReplaceCommand`](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/ReplaceCommand.ts) interface,
so you can implement your own.

To ease such implementation, your can extends existing abstract command classes which mutualize the basics of different replacement techniques:
    - [RegexReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/RegexReplaceCommand.ts) runs a [RegexReplacer](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/RegexReplacer.ts) as long it changes the contents of the current file.
    - [DomReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/DomReplaceCommand.ts) runs a [DomReplacer](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/DomReplacer.ts) on all nodes matched by a DOM selector.
    - [HtAccessReplaceCommand](https://github.com/Javarome/ssg-api/blob/main/src/step/content/replace/htaccess/HtAccessReplaceCommand.ts) replaces sections of an `.htaccess` file.
