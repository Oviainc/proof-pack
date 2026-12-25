# Dossier de preuves

**Un constructeur de dossiers de preuves de travaux pour les métiers et les équipes de services, local d’abord, sans compte, sans abonnement : dossiers écrits en français, anglais et espagnol, interface en 76 langues.**

**Outil en ligne :** https://oviainc.github.io/proof-pack/

![Flux de travail : enregistrer le travail, liste de contrôle et références de photos, dossier signé à la sortie](assets/workflow.svg)

![Aperçu de l’outil : une page de dossier stylisée avec ses lignes de contrôle et sa ligne de validation](assets/preview.svg)

## Ce que nous avons construit

Nous avons construit cet outil pour le vide que tout métier et toute équipe de services connaît bien : le travail est bien fait, et des mois plus tard quelqu’un demande ce qui a été fait exactement, quel jour, et si le client a convenu que c’était terminé. La mémoire répond mal. Un dossier construit pendant le travail répond en une page.

Avec cet outil, nous pouvons :

- Ouvrir sur une **entreprise fictive de démonstration**, Verano Studio, dont les travaux de démonstration en anglais, en français et en espagnol portent une bannière clairement indiquée, pour que les listes de contrôle, les références de photos, les notes et la validation aient déjà de quoi travailler ; un clic efface la démonstration définitivement et repart de zéro
- Ouvrir un **dossier de travail** pour chaque travail : nom du client, titre du travail, date du travail, une ligne d’adresse ou de lieu, un statut, et la langue dans laquelle le dossier s’imprimera
- Travailler une **liste de contrôle datée** sur chaque travail : chaque élément porte un libellé et un état fait ou non, cocher un élément inscrit la date à laquelle il a été contrôlé, et le décocher efface cette date, de sorte que la liste montre quand chaque étape a réellement été terminée, et non quand la liste a été écrite
- Conserver des **références de photos** sur le travail : un nom de fichier et une courte note par photo, de sorte que le dossier pointe vers l’image exacte qui prouve l’étape
- Ajouter des **notes datées** au fil du travail : ce qui a été trouvé, ce qui a changé, ce que le client a demandé, chaque note portant sa propre date
- Enregistrer la **validation du client** sur le travail lui-même : le nom du client et la date, saisis au moment où le client valide, et imprimés comme ligne de clôture du dossier
- Enregistrer le **résultat de la validation** sur le même dossier : accepté, accepté avec réserves, ou non accepté, imprimé dans le dossier à côté de la signature, pour qu’un dossier signé dise ce que le client a réellement accepté, et pas seulement qu’il a signé
- Garder les **réserves** sur le travail : chaque point que le client n’accepte qu’avec une reprise encore à venir, une ligne chacun avec la date avant laquelle il doit être levé, et un cachet de levée avec sa propre date une fois la reprise faite, imprimés dans le dossier entre les notes et la validation
- Lire les **réserves ouvertes par date de levée** dans une vue Réserves par date de levée : chaque réserve encore ouverte regroupée comme en retard, à lever dans les 7 prochains jours, à lever plus tard, ou sans date de levée, chaque groupe avec sa part de toutes les réserves ouvertes, lue depuis les dates de levée déjà inscrites au dossier, pour que la reprise déjà en retard soit un chiffre sur la page, et non une surprise dans un désaccord ultérieur
- Lire les **travaux par client** dans une vue Travaux par client : chaque client regroupé avec son nombre de travaux et sa part de tous les travaux, combien de ses dossiers sont signés, et combien de réserves restent ouvertes pour lui, lu depuis le nom du client déjà inscrit sur chaque travail, pour que le client qui attend encore une signature ou une reprise soit un chiffre sur la page, et non un souvenir ; un travail sans client inscrit figure dans son propre groupe, jamais écarté en silence
- Lire les **travaux par statut** dans une vue Travaux par statut : chaque travail regroupé comme ouvert, en cours, ou terminé, dans cet ordre de travail, chaque groupe avec son nombre de travaux et sa part de tous les travaux, combien de ses dossiers sont signés, et combien de réserves y restent ouvertes, lu depuis le statut déjà inscrit sur chaque travail, pour que l’état du registre soit un chiffre sur la page, et non un parcours de la liste des travaux ; un travail sans statut, ou avec un statut que le dossier ne reconnaît pas, se lit comme ouvert, jamais écarté en silence
- Lire les **dossiers par validation** d’un coup d’œil : chaque travail réparti entre accepté, accepté avec réserves, non accepté, signé sans résultat enregistré, et pas encore signé, avec les réserves encore ouvertes comptées à côté de celles levées, pour que les travaux qui attendent encore une signature ou une reprise restent visibles
- Lire la **complétude d’un coup d’œil** sur chaque travail : nombre d’éléments terminés et pourcentage, photos au dossier, nombre de notes, et signé ou non, de sorte qu’un dossier auquel il manque sa preuve se voit avant son départ
- **Imprimer un dossier propre** par travail depuis le navigateur : nom et contact de l’entreprise, client, travail, date et lieu, la liste de contrôle avec ses dates, les références de photos avec leurs notes, les notes datées, les réserves avec leurs dates de levée prévue et de levée, et la ligne de validation avec son résultat, le tout dans la langue choisie sur le dossier du travail
- Enregistrer le **profil de l’entreprise** une seule fois, nom et contact, et le voir en tête de chaque dossier
- Exporter ou importer une **sauvegarde JSON** de tout : le profil de l’entreprise et chaque travail avec sa liste de contrôle, ses références de photos, ses notes, ses réserves et sa validation

## Pour qui nous l’avons construit

Les métiers, les installateurs, les équipes de réparation et d’entretien, les équipes de nettoyage, les paysagistes et les petites équipes de services qui doivent montrer ce qui a été fait sur un travail et le faire signer par le client, en particulier les équipes qui travaillent avec des clients dans plus d’une langue et qui en ont assez des preuves éparpillées entre pellicules, fils de messages et mémoire.

## Les langues, correctement

L’interface porte l’ensemble complet des langues OVIA : un **sélecteur de 76 langues**, l’anglais comme source, les libellés français et espagnols rédigés à la main, et les 73 autres langues passant par le même flux de traduction que le site OVIA. Chaque travail porte aussi **sa propre langue de dossier** : un client qui reçoit des documents en français reçoit un dossier en français, même si l’équipe travaille en anglais au quotidien. L’interface et le texte du dossier, dans chacune de ces trois langues, sont écrits dans cette langue, et non passés par une traduction automatique mot à mot.

## Comment l’avantage se construit

- **Vos dossiers s’accumulent ici.** Chaque travail clos avec un dossier signé rend le prochain litige, la prochaine question de garantie ou la prochaine visite plus faciles à traiter. Cet historique structuré qui grandit est un coût de changement qu’aucune pellicule ne peut égaler.
- **La profondeur des langues est le créneau.** Les outils mondiaux ajoutent souvent les langues comme une mince couche de traduction. Nous avons écrit le parcours entier et le dossier imprimé, en français, en anglais et en espagnol dès le départ, et l’interface porte 76 langues.
- **La validation vit sur le dossier.** Une ligne de signature recueillie à la fin du travail, sur le même dossier que la liste de contrôle et les notes, lie la preuve à l’accord. Des applications séparées ne font jamais ce lien.
- **Les dates de levée se relisent, elles ne se mémorisent pas.** Les réserves ouvertes sont regroupées selon la date de levée écrite sur chacune, pour que ce qui est déjà en retard et ce qui arrive à échéance cette semaine se voie d’un coup d’œil, dans les mêmes trois langues, avant que le client ait à le demander.
- **Les clients se relisent, ils ne se mémorisent pas.** Les travaux sont regroupés selon le client écrit sur chacun, avec ses dossiers signés et ses réserves ouvertes à côté du compte, pour que qui attend encore, et quoi, se voie d’un coup d’œil, dans les mêmes trois langues, avant que le prochain travail pour ce client commence.
- **Le statut se relit, il ne se cherche pas.** Les travaux sont regroupés selon le statut écrit sur chacun, dans l’ordre où le travail le traverse, avec leurs dossiers signés et leurs réserves ouvertes à côté du compte, pour que ce qui reste ouvert, ce qui est en cours, et ce qui est terminé se voie d’un coup d’œil, dans les mêmes trois langues, avant que le prochain travail soit réservé.
- **Une réserve porte ses dates.** Chaque réserve siège sur le travail avec la date avant laquelle elle doit être levée et la date où elle l’a été, pour qu’un dossier accepté avec réserves dise exactement ce qui reste dû et pour quand, au lieu de le laisser à un désaccord ultérieur.
- **La complétude se voit avant l’impression.** Un dossier qui montre ses propres manques, un élément non coché, une validation absente, se termine sur place au lieu d’être discuté plus tard.
- **Il s’insère dans le rythme de fin de travail.** Ouvrir le dossier, cocher la liste et faire signer le dossier ne sont pas des tâches ponctuelles ; c’est le rythme de la fin d’un travail. Un outil qui tient dans ce rythme reste.
- **Les clients le voient.** Chaque dossier qu’un client signe vient d’ici, les partenaires découvrent l’outil à travers les documents eux-mêmes.

## Local d’abord et privé

Il n’y a ni compte ni serveur. Tout est stocké uniquement dans le stockage local du navigateur, sur l’appareil où l’outil est utilisé. Rien n’est envoyé nulle part. Exportez une sauvegarde régulièrement, et importez-la sur un autre appareil au besoin.

Les références de photos sont des noms de fichiers et des notes, seulement. Les photos elles-mêmes n’entrent jamais dans l’outil, ne quittent jamais l’appareil et ne sont envoyées nulle part : elles restent sur l’appareil ou le stockage de l’utilisateur, et le dossier se contente de les nommer pour que la bonne image se retrouve en quelques secondes.

## Pour commencer

Ouvrez l’outil, ajoutez le nom et le contact de l’entreprise une seule fois, ouvrez le premier dossier de travail, travaillez la liste de contrôle pendant le travail, et imprimez le dossier pour le faire signer par le client. Aucune étape d’inscription ne se met en travers.

## La version gérée : Prove It on Paper

Dossier de preuves est la porte d’entrée gratuite de **Prove It on Paper**, le système OVIA pour les preuves de travaux exploité comme service géré. L’outil montre le rythme à la main : enregistrer, contrôler, référencer, noter, signer. Prove It on Paper est l’évolution qui fait tourner ce même rythme pour l’entreprise, dossiers ouverts dès la réservation des travaux, listes de contrôle et références de photos rassemblées pendant le travail, et un dossier signé classé pour chaque travail, prêt chaque fois qu’un client, un assureur ou un litige demande ce qui a été fait et quand. L’outil gratuit reste complet et local dans tous les cas ; le système géré est simplement là lorsque le volume des travaux dépasse le temps disponible pour construire les dossiers à la main.

## Licence

MIT, voir `LICENSE`.
