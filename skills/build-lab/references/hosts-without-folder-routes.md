# Hosts without folder routes

Read this when the host can show a page but doesn't turn folders into routes, such as a plugin that adds an app to a workspace or a single-page app that matches its routes in code. The conventions stay the same. This covers how the section finds its labs, how a lab gets an address, and what to check before building the shell.

## Prove the host first

Build one throwaway page before the shell. It imports one production component and shows one control, built the way the host builds for real use. A host's build and page rules can reject a panel that works in a plain dev server, and that is cheaper to learn with one page than with a finished section.

Done when moving the control changes the component in the running host, and you can say how each of these behaves:

- **Updates.** Change the component's production default and confirm the open page picks it up, by hot reload or by the host's own rebuild command.
- **The panel.** Confirm it builds, is styled, and leaves the host's own chrome usable. [The DialKit reference](../../lab-work/references/dialkit.md#when-the-panel-wont-build-or-display) covers the fixes.
- **The pane.** Find out what scrolls, and whether the page fills the window. A subject sized from the window renders differently in a host that gives the page a smaller pane.

## List the labs

Keep one folder per lab. When the host's page code can't read the directory, generate the list from the folders at build time, or keep it in one module that maps each slug to its metadata and component.

For a list kept by hand, add a test that compares it with the folders and fails on a folder that is missing from the list or an entry with no folder. Adding a lab then takes its folder and one line. Lab state still comes from the folder's contents, so the freeze script updates a frozen lab's entry along with its folder.

## Give each lab an address

Every lab needs an address that opens it directly, and every variant needs one that survives a reload and can be shared. Use the host's own way of putting state in an address. For instance, where the host owns the URL and hands the page a route value, put the slug and the variant in that value and change them through the host's navigation.

Where the conventions say `/lab/<slug>` or `?v=<name>`, use the host's form of each. Record both forms in the host's agents file.

Done when a copied link to a lab and to one of its variants opens the right thing in a new tab, and a frozen lab's record opens at the address the live lab had.

## Exposure

The host's sign-in or permissions usually decide who can open the section, so apply the chosen exposure there. `noindex` and sitemap rules apply only when the host serves public pages.
