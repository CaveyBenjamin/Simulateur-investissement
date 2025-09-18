# Simulateur-investissement
Ce projet simule la croissance d’un investissement avec taux fixe
def investissement(capital_initial, taux_annuel, duree):
    capital = capital_initial
    rendements = []
    
    for annee in range(1, duree + 1):
        capital *= (1 + taux_annuel/100)
        rendements.append((annee, capital))
    
    return rendements

# Exemple : investir 1000€ à 5% pendant 10 ans
resultat = investissement(1000, 5, 10)
for annee, valeur in resultat:
    print(f"Année {annee} : {valeur:.2f} €")
