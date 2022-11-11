`ssg-api` has been developed to generate the [RR0 website](https://rr0.org),
so [its repository](https://github.com/RR0/rr0.org) is a good place to find examples.

A good place to start is to look at RR0's [build source code](https://github.com/RR0/rr0.org/blob/master/build.ts) to see
how it initializes and run its configuration, comprised of:

- a [TimeReplaceCommand](https://github.com/RR0/rr0.org/blob/master/time/TitleReplaceCommand.ts) to replace `<time>yyyy-mm-dd hh:mm</time>` tags with links to a page about that very date.
- a [PlaceReplacer](https://github.com/RR0/rr0.org/blob/master/place/PlaceReplacer.ts) to be used through a `ClassDomReplaceCommand("place", new PlaceReplacerFactory(placeService))` to replace `<span class="place">Paris (France)</span>` tags with a clickable tag to display the map of the mentioned place.
- a [OutlineReplaceCommand](https://github.com/RR0/rr0.org/blob/master/outline/OutlineReplaceCommand.ts) to insert an outline of the current HTML page.
- a [LinkReplaceCommand](https://github.com/RR0/rr0.org/blob/master/LinkReplaceCommand.ts) to insert navigation links matching the `"start"`, `"contents"`, `"prev"` and `"next"` relationships of the current HTML page.
- a [CopyStep]() to copy images in the output dir;
- a [RR0SsgContext](https://github.com/RR0/rr0.org/blob/master/RR0SsgContext.ts) specializes `SsgContextImpl` aht adds access to locale-specific messages and time context.
- a [AnchorReplaceCommand](https://github.com/RR0/rr0.org/blob/master/anchor/AnchorReplaceCommand.ts) to add trailing slash to links and a `target="_blank"` if the url is outside of the current website.
- a [CaseDirectoryStep](https://github.com/RR0/rr0.org/blob/master/science/crypto/ufo/enquete/dossier/CaseDirectoryStep.ts) and [PeopleDirectoryStep](https://github.com/RR0/rr0.org/blob/master/people/PeopleDirectoryStep.ts) to generate live indexes of UFO cases and people subdirectories.
