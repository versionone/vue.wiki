Until Vue is appropriately named and publishable to npmjs.org, we are publishing the built output of Vue to a specific branch in the Vue repo. Here are the steps to publish a new version of Vue while this transition is still under progress.

1. `git clone git@github.com:versionone/vue.git && cd vue`
2. `git checkout master`
3. Make changes to Vue source and commit them as appropriate
     - if making SVG icon changes, be sure to run `npm run build:icons` and commit the built Icon related files
4. Ensure your changes are valid and pass tests: `npm run lint && npm test`.
5. Once passing, push your changes to `origin/master`.

---
DRAFT
6. `git checkout published && git pull --rebase origin master` to update the published branch to master.

we need to prepare for publishing by building Vue. This can be done with `npm run build`. This will build Vue into the root directory.
6. 
