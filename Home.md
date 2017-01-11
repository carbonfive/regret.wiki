Welcome to the regret wiki!

Ideas and To-dos:

Viewports:

- ~~Support multiple viewports~~
- Support arbitrary code execution between viewport changes
- ~~Allow viewport sizes to be defined via config~~
- Allow a default set of viewports be tested against

Testing DSL:

- Allow for mixin methods
- Try to allow for a binding of Capybara `page` so that it does not have to be passed in every time
- Allow for name to be optional -- could be composed of something... clever?

Workflow:

- ~~Manifest of diffs for a test run (perhaps build up and tear down the manifest by implementing reset! and report! methods)~~
- Rake task for easy accept/reject of screenshots (make this interactive or patch-like for bonus points)
- Screenshot diffs can all be seen on a web page for easy viewing
- ~~Cleanup of old screenshots based on manifest~~

Driver integration:

- Try to find appropriate methods for most popular drivers
- Allow lambda for arbitrary resize/selector methods for lesser-known drivers
