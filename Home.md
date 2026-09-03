# Leaflet-providers release process

1. checkout `master` branch and pull changes from origin:
      
        git checkout master
        git pull origin master

2. Add changes to `CHANGELOG.md` (and commit them)
3. Release (also pushes to github and publishes to npm)

        npm version patch

   or

        npm version minor

Ref https://docs.npmjs.com/cli/v7/commands/npm-version#description

