## Bonus A

Réponse signée v1 :

<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/73ea5d45-ffb2-4a18-917a-1a2bf0e476d0" />

Réponse signée v2 :

<img width="958" height="476" alt="image" src="https://github.com/user-attachments/assets/462bdb70-9e9c-489f-abdb-f307ffa0df2d" />

Après un commit sans toucher à deploy/modele.env, le modèle en service était :

<img width="959" height="477" alt="image" src="https://github.com/user-attachments/assets/79f65f66-0d90-4d3d-a16b-4534cace8ca6" />

Le pipeline relit deploy/modele.env et écrase la bascule faite à la main. En production, on préfère la bascule par commit, car elle est tracée, testée, reproductible et facile à annuler.

## Bonus B

Empreinte SHA-256 de mon modèle v2 :

1c5bc4c46d24027606b7cb74a5d10cb8ab661a71c6b411af3f2d9d790fa1d7b6

capture du pipeline avec .modele-en-cours.gguf: OK:

<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/440deda0-9a09-449d-97b3-fffda9018e67" />

capture de la commande list-object-versions dans CloudShell:

<img width="959" height="275" alt="image" src="https://github.com/user-attachments/assets/3a4038c0-aaa2-430a-a960-77457c1623fa" />

capture de l'interface qui répond sur IEEE avec ieee-assistant:v2 dans l'en-tête:

<img width="959" height="476" alt="image" src="https://github.com/user-attachments/assets/38b23a3c-1198-488c-b40f-bb35ae95a39d" />
