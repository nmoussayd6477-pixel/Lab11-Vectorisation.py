# Lab11-Vectorisation.py
import numpy as np
A = np.array([5, 10, 15, 20])
B = np.array([1, 2, 3, 4])
addition = A + B
multiplication = A * B
puissances = A ** 2
angles = np.linspace(0, np.pi, 5)
sinus = np.sin(angles)
logarithmes = np.log(angles[1:]) 
exp_A = np.exp(A)
sqrt_B = np.sqrt(B)
masque = A > 10
valeurs_filtrees = A[masque]

addition_scalaire = A + 5

M = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
vecteur_ligne = np.array([10, 20, 30])
resultat_ligne = M + vecteur_ligne



vecteur_colonne = np.array([[10], [20], [30]])
resultat_colonne = M + vecteur_colonne
C = (A * 2) + np.sin(A) - np.mean(A)
log_A = np.log(A)
filtre_log = log_A[log_A > 2]
print("A + B =", addition)
print("Valeurs de A > 10 :", valeurs_filtrees)
print("M + ligne :\n", resultat_ligne)
print("M + colonne :\n", resultat_colonne)
print("Opération composite C :", C)
