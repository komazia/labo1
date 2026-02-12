## Clarifications et aide supplémentaire

- Jusqu'à présent, nous avons utilisé la job `checkout` avec le code de base provenant de CircleCI. Il est cependant possible de simplement faire un git clone en _lignes de commandes_ du (ou des) repo(s) que vous cloner.

- À chaque commande (chaque ligne `run`) dans une job, CircleCI déclenche un nouveau processus à la racine du répertoire. Si vous souhaitez vous déplacer (avec la commande `cd`) puis faire une autre commande dans le répertoire, vous pouvez utiliser la [syntaxe multiligne](https://circleci.com/docs/configuration-reference/#shorthand-syntax:~:text=Each%20run%20declaration%20represents%20a%20new%20shell.%20It%20is%20possible%20to%20specify%20a%20multi%2Dline%20command%2C%20each%20line%20of%20which%20will%20be%20run%20in%20the%20same%20shell).

  ```
  - run:
    command: |
      echo Running test
      mkdir -p /tmp/test-results
      make test
  ```

- Il est possible d'utiliser plusieurs **orbs** dans un même fichier de configuration yml.

- Lors d'un `cp` sous linux, les fichiers cachés (comme .env) sont omis. utilisez la _switch_ -rT pour votre copie des fichiers de build vers public.

- Chaque `job` fait usage d'une nouvelle machine pour effectuer son travail. Cela veut dire que le contenu d'une machine lors d'une job ne peut être utilisé dans la suivante. Cependant, il est possible d'utiliser des [workspaces](https://circleci.com/blog/deep-diving-into-circleci-workspaces/) pour faire ce travail. La job `integrationFrontend` peut persister son résultat dans une workspace pour la job de déploiement avec ce _step_:

```
- persist_to_workspace:
          root: .
          paths:
            - 3w5-h26-tp2-backend-test1
```

- La job `deploy` pourra récupérer le contenu du workspace avec ce step:

```
- attach_workspace:
          at: .
```