### Prérequis
- [Ruby v**2.40** et +](https://www.ruby-lang.org/en/downloads/)
- [RubyGems](https://rubygems.org/pages/download)

### Installation de Jekyll et Bundler:
- https://jekyllrb.com/docs/installation/

### Création d'un site Jekyll sur localhost
1. À partir d'une ligne de commande dans un dossier de votre choix, générer les fichiers de base du site avec la commande: ``jekyll new myblog``, cette étape peut prendre quelques moments.
2. Une fois les fichiers créés, ``cd myblog``
3. On build le site avec bundler ``bundle exec jekyll server``
4. Naviguer à http://localhost:4000/

### Hosting sur github pages
1. À la racine du site, créer le dossier `mkdir ".github/workflows"`
2. Créer le fichier `gh-pages.yml` dans le dossier workflows créé.
3. Copiez ces lignes dans le fichier yml:   
 
    ```yaml
    name: Build and deploy Jekyll site to GitHub Pages
    
    on:
      push:
        branches:
          - master
    
    jobs:
      github-pages:
        runs-on: ubuntu-latest
        steps:
          - uses: actions/checkout@v2
          - uses: helaili/jekyll-action@v2
            with:
              token: ${{ secrets.BUILD_TOKEN }}
    ```
    Ce fichier de config permet de build le site Jekyll à chaque push sur la branche master, mais pour se faire, il faut les authorisations nécessaires 
pour accéder à l'API github. Il faudra donc créer un personnal access token authorisant le push et le build du workflow.
4. Sur votre compte github, allez dans vos paramètres de compte à **Settings > Developer settings > Personal Access Tokens** et cliquez sur le bouton **"Generate new token"**. Entrez votre mot de passe et cochez la case **workflow**, assurez vous que la section **repo** soit aussi cochée, donnez lui un nom, puis générez le token.
5. Sauvegardez le token généré sur votre machine locale 
   
   - **ATTENTION**: ne rechargez pas la page avant d'avoir fait cette étape, vous n'aurez plus accès au token et devrez en recréer un nouveau
6. Une fois que le token a été sauvegardé, créez un repository github publique (important) et vide.
7. Allez dans les **Settings** du dépôt git, puis **Secrets**
8. Cliquez sur **New Repository Secret**
9. Donnez lui le nom **BUILD_TOKEN** et la valeur du token généré précédemment.
10. Vous pouvez maintenant push le site hosté sur localhost sur la branche master du dépôt github
11. 