# anvil — releases

Binaires publics du client `anvil` de la Forge.

Ce dépôt ne porte **que** des releases : pas de code source, pas d'historique.
Le code vit ailleurs ; ici on publie l'artefact et sa somme de contrôle.

## Installer

Le binaire est **public** — les credentials sont les seuls gardiens de la forge.
Il n'embarque aucun secret.

Vérifiez **avant** d'exécuter. Le hash voyage par la page GitHub (TLS), l'asset par
le CDN : deux canaux distincts, ce qui suffit pour cette v1. La signature du binaire
viendra en v2.

```bash
# depuis la page Releases, récupérez l'asset de votre plateforme + SHA256SUMS
shasum -a 256 -c SHA256SUMS        # attendu : anvil-darwin-arm64: OK
chmod +x anvil-darwin-arm64 && mv anvil-darwin-arm64 /usr/local/bin/anvil
```

**Une somme qui ne correspond pas : on n'exécute pas.** On redemande à l'opérateur.

## Premier geste

```bash
anvil login
```

Ouvre une page locale sur `127.0.0.1`, protégée par un jeton à usage unique. Vous y
collez le colis que l'opérateur vous a transmis par le coffre. Le secret ne transite
jamais par autre chose que cette page.

## Plateformes

Publiées au cas par cas selon les besoins. Ouvrez une issue si la vôtre manque.
