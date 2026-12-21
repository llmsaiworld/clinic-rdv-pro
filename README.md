# CliniqueRDV Pro — démo concept
Système rendez-vous cliniques/cabinets: réservation en ligne anti-doublon créneau, services, médecins, agenda statuts, patients, caisse, statistiques 7 jours, réglages white-label (nom/couleur/tél/adresse), arabe RTL + français.
Sécurité démo: PIN équipe créé au 1er usage (hash salé SHA-256, jamais codé/affiché), limite 5 essais -> blocage 5 min persistant, échappement XSS, normalisation localStorage, CSP, no-referrer, export avec avertissement.
Limites: localStorage un navigateur; production = comptes serveur par rôle + BDD synchronisée + rappels SMS/WhatsApp. Domaine non inclus. Photos Unsplash licence libre à remplacer par photos client.
