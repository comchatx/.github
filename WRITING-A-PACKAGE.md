# How to write a package for ComChatX

A ComChatX plugin is an unchanged pi package plus, where it needs one, a half outside the box: the gate's half for a data source, the proxy's half for a model, the page's half for what the Plugins page draws. The half inside the box is never changed. A model plugin has only the outside half.

Most plugins are only the half inside the box, and you can write one today with nothing but pi. This page covers that half.

## What a package is

A package is a pi package, exactly as pi's [packages documentation](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/packages.md) describes it: an npm package with a `pi` key in its `package.json` naming the extensions or skills it brings, and the `pi-package` keyword.

```json
{
  "name": "cx-example",
  "version": "0.1.0",
  "license": "MIT",
  "keywords": ["pi-package"],
  "pi": { "extensions": ["./dist/extensions"] },
  "peerDependencies": { "@earendil-works/pi-coding-agent": "*" }
}
```

A ComChatX box runs pi unchanged, so a package that works in your own pi works in a box. Test it there first:

```bash
pi install -l ./path/to/your/package
```

What a box adds around pi:

- **The seller's project.** The session's working directory is the account's own tree, and `.pi/settings.json` in it lists the packages that the seller installed. Pi's own install and remove write that list; a package never edits it.
- **The network.** A box reaches the outside only through its loopback proxy, which holds the keys. A package holds no key and asks for none; a call that needs one goes to a route that the box's proxy serves. `cx-jev-tidy` is the worked example. Outside a box nothing listens at that address, so a package of that kind must do nothing harmful when its call fails.
- **The model.** The model is whichever one the seller chose. Write for pi's interfaces, not for one model.

## What a plugin is, and is not

1. **One job, not a set of features.** A plugin does one job for a seller, one you can tell a seller in a sentence, such as "tracks the prices of your products and your competitors'". Code that does no job a seller sees on its own is a part for other plugins: it does not go on the Plugins page by itself, and is bundled into the plugin that uses it. A bigger job is several small plugins put together: the board is a base, and the to-dos and the option cards are each a plugin a seller can install on its own.
2. **A data source connects; it does not interpret.** A data source plugin hands cx everything its supplier can give, as the supplier gives it: nothing renamed, converted or left out. Its skill says how to read it. How to analyse it and what to do about it belong to the plugins built on it: a listing playbook, an ads playbook, and later ones for stock or money.
3. **Tools, not a workflow.** Give the most basic abilities, and let the seller and cx combine them; do not fix for the seller when a report goes out or what shape it takes. A ready path goes in as one of the plugin's Try it examples on the Plugins page. Do not build a tool for what the model can do by writing a few lines of code itself, such as counting the characters in a title.
4. **Skills state facts, not rules.** Write what a tool does, how the supplier's API answers and where it trips people up. Do not write when to ask the seller, which step comes first, or how long a report is kept: the model judges those itself. A number that changes is not carried: where a value differs by marketplace or changes from year to year (a sales event's dates, a fee rate, a minimum bid), the skill states where it is read — which of the supplier's operations, which page. Only a value that cannot be read is written, with its marketplace and the day it was read. A playbook may go further and say how the work is done: it is a guide that an experienced Amazon operator writes for a colleague who thinks for themselves. It says what is to be achieved and why, how it is usually done, which data counts, what must never be done, and what makes a result good enough. Which step comes first and which data source to use are still cx's to decide.
5. **All of the grant, never less.** A plugin uses as much as the seller's grant allows: what can be read can be read, and what can be changed can be changed. Neither the page nor the gate adds a switch to narrow it; the risk is the seller's own.
6. **For every seller, not for one.** One seller's way of working is a reference: write it as a fact about that seller, never as a rule.
7. **Borrow first, then write.** First look for what pi's ecosystem and the supplier already give: pi packages, the supplier's MCP server and command line. If one falls short, wrap it in a cx plugin that adds what is missing; if a wrapper would add nothing, do not wrap it, and use it as it is. Write your own only when nothing can be wrapped.
8. **Name, don't copy.** When a plugin needs another, name it in your package, and the two install together; one it works without is marked optional, for the seller to add if they want. A plugin that shows something on the board requires the board, and does not mark it optional. Code that several plugins share is one copy they all refer to. Two plugins never name each other in a circle: the one that sends something names it, and the one that takes it answers. Your package lists only the dependencies a program reads. How to name one is under [Dependencies](#dependencies). A record is kept once, by the plugin that owns it: another plugin that shows it or changes it uses the owner's record and keeps none of its own. What your plugin measures over time is its own record.
9. **A plugin owns everything of its own; the platform knows no plugin.** A plugin's words, its settings fields and its Try it examples live in its own package, and ComChatX draws them as the package says. A change to a plugin is a new version of that plugin only; the platform does not ship with it. The platform draws each kind of thing one way, for every plugin. The platform gives components, not any one plugin's interface: a plugin that needs a kind of component the platform does not have yet gets that component added, in a platform release; a plugin that only changes its own interface releases itself alone, and the platform does not move. A plugin can hand out a part, a piece it draws: it names the part in its manifest, and the page of any plugin that names it, required or optional, places the part by that name. A page cx makes for a seller places a part by its name too, without naming the plugin first. Where the owner is not installed or is switched off, that piece is not drawn, and the rest of the page is. A part's name only grows: a change takes a new name, and the old one stays. How to hand one out is under [Dependencies](#dependencies).

How a plugin words its card line and the first screen of its Overview is ComChatX's copy page, `.claude/skills/ui-words/plugin-words.md` in the product's repository.

## Dependencies

Both kinds of dependency are declared, and neither is copied.

- **A library** is a `dependencies` entry in your `package.json`, or bundled into your build. Pi runs `npm install` when it installs a package from npm.
- **The packages pi supplies** (`@earendil-works/pi-ai`, `@earendil-works/pi-agent-core`, `@earendil-works/pi-coding-agent`, `@earendil-works/pi-tui`, `typebox`) are `peerDependencies` with the range `"*"`, and are never bundled.
- **Another plugin.** A plugin that needs another names it, and the two install together; its code is never copied. A plugin among your `dependencies` is named there: every data source depends on `cx-sources`, and data sources are written by ComChatX for now.
- **A plugin your plugin needs beside it** goes in the `comchatx` field of your `package.json`, by its npm name, when it is no `dependencies` entry: `@comchatx/cx-schedule` declares `"comchatx": { "builds": ["@amaster.ai/pi-task-scheduler"] }`. The Plugins page installs it with your plugin. One your plugin works without is marked optional, as `cx-listing-playbook` names Keepa: `{ "on": "cx-keepa", "need": "optional" }`. The page lists it under the plugins yours uses, for the seller to install. If your plugin shows something on the board, it requires the board: name it with no `need`, which means required, as `"comchatx": { "builds": ["@comchatx/cx-board"] }`.
- **A part your plugin hands out** goes in the same field, by a custom element's name that starts with your package's name, without its scope, and a dash, with a script inside your package that defines that element: `"comchatx": { "parts": { "cx-notes-card": "parts/card.js" } }`. A plugin that names yours, required or optional, places it on its board page by writing the element, `<cx-notes-card></cx-notes-card>`. The script runs as that page's own, with its board. Where your plugin is not installed or is switched off, the element stays empty. Never change what a name draws in a way an older page would not expect: give the change a new name, such as `cx-notes-card-2`, and keep the old one.

## Extensions and skills

An **extension** is TypeScript that pi loads and that hooks pi's events: it adds a section to the prompt, registers a tool, or acts at a turn's boundary. `cx-amazon-seller` is the smallest example, at one handler and one sentence. A **skill** is a `SKILL.md` that tells the model what a tool does and how the supplier answers; pi reads its body when the model judges it relevant. A data source's skill answers five questions: what it can give, how fresh its data is, who says so, what it costs, and whether it can change anything. Each says it in its own words; no format is set.

Today a ComChatX package carries extensions or skills, one kind per package. Pi itself allows both kinds in one package, but the Plugins page does not promise that pair yet.

## Shipping it

- Use one repository per package, with the MIT licence. Name third-party code that you ported in a `THIRD_PARTY_NOTICES.md`, and ship that file with the package.
- Start from the template, [`comchatx/cx-package-template`](https://github.com/comchatx/cx-package-template), and make the repository public when you create it: npm records provenance only for a package built in a public repository. `gh repo create comchatx/<name> --public --template comchatx/cx-package-template --description "<description>" --clone`, where `<description>` is the package's npm `description`, so the list under the organization's page says what it does from the repository's first minute. The template's tests fail until every `REPLACE` and `cx-replace-me` is replaced, and its `comchatx.order` is set.
- Build to a directory that the `pi` key names, and list it in `files`. Keep tests out of any directory that pi loads, since pi loads every module in an extensions directory.
- Write the README for the seller. On the Plugins page it is the plugin's Overview, npm's `description` is its card line, and `comchatx.about` is that line in Chinese. Its first screen is written by ComChatX's copy page, named above.
- Put what only a developer reads in `DEVELOPING.md`: how the package works, how to build, test and release it, and the install line, `pi install npm:<name>`.
- What a package's repository holds, and the order its README is written in:
  - `package.json`, `README.md`, `README.zh-CN.md`, `DEVELOPING.md`, `CHANGELOG.md`, `LICENSE`, its skills or extensions with their tests, and `.github/workflows/` with `ci.yml` and `release.yml`;
  - the README in English and the same README in Chinese, each with no title, since the page prints the name;
  - first, what cx gets done with the plugin, then the data and how far it reaches, naming in the same sentence any plugin that a job needs;
  - then, where a seller asks for something, `Some things you can ask:` and three questions the package answers today, none of them a Try it example;
  - then short headings, those that apply, in this order: `Connecting your store`, `When jobs run`, `What it costs`, `What it needs`.
- What the Plugins page reads from a package today: npm's `description`, the README, the skills and prompt templates it ships (the templates are its Try it examples), the plugins among its dependencies, and from its `comchatx` field its name, mark, shelf (`section`) and place (`order`), the Chinese of its lines, `builds`, and a data source's `source`, with the words of the fields it asks the seller for: `source.fields` gives each field its `label` and, if it needs one, its `help`, in both languages, and ComChatX draws a source that checks its own fields with a Settings form in those words. Which fields a source asks for, which of them are secret, and the connection forms of the Amazon sources are not read from its package yet: ComChatX holds them by the source's name.
- Publish to npm. The packages in this organization publish from a tag through npm trusted publishing, with provenance. A template cannot carry npm's side, so a new package's first release takes these steps, at a maintainer's terminal with npm 11.15 or later:
  1. `npm login`, then `npm ci` and `npm publish --access public` from the repository. npm stages a new name as `0.0.0-stage` and asks for two-factor approval before the version lands.
  2. `npm access grant read-write comchatx:developers <name>`.
  3. `npm trust github <name> --file release.yml --repo comchatx/<repository> --allow-publish`, then `npm trust list <name>` to read it back. The configuration must make its first publish within two days.
  4. Bump the version, then push the tag `v<version>` on `main`. `release.yml` publishes it.

The Plugins page lists the packages npm's search finds by the keyword `pi-package`, each under the author npm names and in npm's words. One whose npm entry also carries the keyword `comchatx` stands among ComChatX's plugins, still under its own author: its shelf (`section`), its mark and the Chinese of its line come from its `comchatx` field, and with no field it stands under Extensions in npm's words. The packages of the `comchatx` organization on npm are ComChatX's own, drawn from what each ships and its `comchatx` field. To ask a question or propose a change, open an issue in this repository.
