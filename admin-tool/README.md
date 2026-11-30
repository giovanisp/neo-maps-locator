# Backoffice locale (PHP vanilla)

Questo tool gestisce il dataset master e genera il JSON pubblico.

## Avvio
1. Crea `config.local.php` (vedi README principale)
2. Allinea il master ai dati pubblicati (dalla root del repo): `cp docs/data/parishes_public.json admin-tool/data/parishes_master.json`
3. Avvia il server locale:
```
php -S localhost:8000 -t public
```
4. Apri `http://localhost:8000`

## Funzionalità
- Login admin
- CRUD parrocchie
- Geocoding lat/lng via Nominatim
- Rigenerazione automatica del JSON pubblico
- Publish con git add/commit/push

## Note
- `config.local.php` e `data/` sono esclusi da git: non forzarne l'aggiunta
- Il Publish si blocca se il master non contiene tutte le parrocchie già pubblicate
- Il JSON pubblico viene filtrato tramite allow-list dei campi