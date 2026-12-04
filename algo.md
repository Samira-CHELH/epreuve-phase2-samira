## Partie 2: algorithme de la commande

### Pseudo-code

ALGORITHME PrixCommande
VARIABLES
  nb, i, quantite : ENTIER
  prix, total, remise, livraison, aPayer : RÉEL
DÉBUT
  total <- 0
  LIRE(nb)

  POUR i DE 1 À n FAIRE
    LIRE(prix)
    LIRE(quantite)
    total <- total + (prix * quantite)
  FIN POUR

  SI total >= 500 ALORS
    remise <- total * 10%
  SINON SI total >= 300 ALORS
    remise <- total * 5%
  SINON
    remise <- 0
  FIN SI

  SI (total - remise) < 200 ALORS
    livraison <- 30
  SINON
    livraison <- 0
  FIN SI

  aPayer <- total - remise + livraison

  AFFICHER("Total :", total)
  AFFICHER("Remise :", remise)
  AFFICHER("Frais de livraison :", livraison)
  AFFICHER("Prix à payer :", aPayer)
FIN