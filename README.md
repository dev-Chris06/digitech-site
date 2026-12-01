# DIGITECH Website

> **Projet fictif.** Ce site a été réalisé dans le cadre d'un projet tutoré. Le principe : fonctionner comme une vraie agence, DIGITECH, et répondre au besoin d'un client. L'agence, ses coordonnées et ses réseaux sociaux ont été créés pour l'exercice.
>
> **Mon rôle :** responsable technique de l'agence. J'ai conçu et développé le site, de la structure des pages à la mise en ligne.

Site vitrine statique de DIGITECH, agence spécialisée dans la digitalisation des entreprises.

Le site présente les services, la méthode de travail, les réalisations, l'équipe, les informations de contact et les pages légales. Il est disponible en français et en anglais.

**En ligne :** [digitechagence.netlify.app](https://digitechagence.netlify.app/) · **Fiche du projet :** [dev-chris06.github.io/projets/digitech.html](https://dev-chris06.github.io/projets/digitech.html)

## Structure des fichiers

```text
.
├── index.html                    Accueil : services, méthode, réalisations, contact
├── equipe.html                   Présentation de l'équipe
├── mentions-legales.html
├── politique-confidentialite.html
├── 404.html                      Page introuvable
├── styles.css
├── main.js                       Menu mobile, animations, envoi du formulaire
├── i18n.js                       Traductions FR / EN et sélecteur de langue
├── _redirects                    Redirection vers la page 404 (Netlify)
├── robots.txt
├── sitemap.xml
└── images/
    ├── logo-header.png
    ├── logo-footer.png
    ├── capture-digitech.png
    ├── team-placeholder.png
    ├── service-site-web.png
    ├── service-application.png
    ├── service-marketing.png
    ├── service-automatisation.png
    └── service-identite.png
```

## Technologies

- HTML
- CSS
- JavaScript natif, sans framework ni étape de build

## Formulaire

Le formulaire de contact est branché sur Formspree.

Endpoint utilisé :

```text
https://formspree.io/f/mwvdjwwq
```

## Hébergement

Hébergé sur Netlify. La redirection `_redirects` renvoie les adresses inconnues vers la page 404.
