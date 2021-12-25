On souhaite créer une application orientée objet java, qui permet de gérer des comptes bancaires. Chaque compte est défini par son code et son solde.
Il existe deux types de comptes: les comptes courants et les comptes épargnes. Un compte courant est un compte qui possède en plus un découvert. Un compte épargne est un compte qui possède en plus un taux d'intérêts. Chaque compte peut subir plusieurs opérations. Il existe deux types d'opérations: versement et retrait. Chaque opération est définie par son numéro, sa date et son montant.

L'application doit permettre de :
1 / créer des comptes
2 / Effectuer un versement d'un montant dans un compte.
3 / Effectuer un retrait d'un montant dans un compte. Pour le compte épargne le retrait ne peut s'effectuer que si le solde est supérieur au montant à 
    retirer, alors que pour le compte courant le retrait peut s'effectuer à condition que le solde finale ne soit inférieur à (-découvert).
4 / Effectuer un virement d'un montant d'un compte vers un autre. (Retirer le montant du compte et le verset vers l'autre compte)
5 / Consulter le solde du compte
6 / Mettre à jour le solde du compte en tenant compte des intérêts. Cette opération ne devrait concerner que les comptes épargnes.
7 / Consulter la liste des opérations effectuées sur le compte
8 / Consulter le total des montants de ces versements
9 / Consulter le total des montants de ces retraits
