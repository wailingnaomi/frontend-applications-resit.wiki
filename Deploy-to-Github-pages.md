[https://dev.to/rolanddoda/deploy-to-github-pages-like-a-pro-with-github-actions-4hdg](https://dev.to/rolanddoda/deploy-to-github-pages-like-a-pro-with-github-actions-4hdg)

## 1. `vue.config.js`

Eerst maak je een nieuw document aan genaamd `vue.config.js` en export je de module door de naam van je project toe te voegen.

```jsx
module.exports={
    publicPath:'/frontend-applications/'
}
```

## 2. Deployen naar Github Pages

Een aantal stappen die ik moet volgen:

- `git checkout --orphan gh-pages`
- `npm run build`
- `git --work-tree dist add --all`
- `git --work-tree dist commit -m 'Deploy'`
- `git push origin HEAD:gh-pages --force`
- `rm -r dist`
- `git checkout -f master`
- `git branch -D gh-pages`
- Navigeer naar het project in github
- Ga naar 'Instellingen'
- Selecteer de `gh-pages` branch en klik op 'Opslaan'

```jsx
const execa = require("execa");
  const fs = require("fs");

  (async () => {
    try {
      await execa("git", ["checkout", "--orphan", "gh-pages"]);
      console.log("Building...");
      await execa("npm", ["run", "build"]);
      // Understand if it's dist or build folder
      const folderName = fs.existsSync("dist") ? "dist" : "build";
      await execa("git", ["--work-tree", folderName, "add", "--all"]);
      await execa("git", ["--work-tree", folderName, "commit", "-m", "gh-pages"]);
      console.log("Pushing to gh-pages...");
      await execa("git", ["push", "origin", "HEAD:gh-pages", "--force"]);
      await execa("rm", ["-r", folderName]);
      await execa("git", ["checkout", "-f", "master"]);
      await execa("git", ["branch", "-D", "gh-pages"]);
      console.log("Successfully deployed");
    } catch (e) {
      console.log(e.message);
      process.exit(1);
    }
  })();
```

Bij devDepedencies moest ik dit toevoegen:
```jsx
"devDependencies": {
      ...
      "execa": "latest"
    },
```

En bij `scripts` moest ik ook nog dit toevoegen:

```jsx
"scripts": {
     ...
     "gh-pages-deploy": "node scripts/gh-pages-deploy.js"
    },
```

Ik heb dit een aantal keer opnieuw moeten doen maar het is uiteindelijk gelukt door een stukje code te veranderen. Ik kwam erachter dat hij bij deze regel verkeerd ging await execa("git", ["checkout", "-f", "master"]); . Mijn eigen branch heet geen master maar main . Na dit te hebben veranderen is het gelukt!