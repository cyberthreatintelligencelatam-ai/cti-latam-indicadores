# Rastros de hunting — CTI-LATAM-2026-TROPADOBRUXO-001 (TLP:CLEAR, CC0 1.0)

Acompaña a `cti-latam-2026-tropadobruxo-001_iocs.csv`, `.json`, `_stix21.json` y `_misp_event.json`. En los archivos importables los valores van en claro porque el formato lo exige: no los abras en un navegador. Fuente de los datos de infraestructura: Hunt.io (https://hunt.io).

| Dónde | Qué buscar | Acción |
|---|---|---|
| Equipos Windows | Carpeta `%LOCALAPPDATA%\ClienteCaixa` | Aislar el equipo y conservar la evidencia |
| Descargas | `CHATPJ.zip`, `CHATPJ.bat` y los hashes del CSV | Bloquear; los hashes duran poco porque el generador cambia el programa en cada paquete |
| Proxy | Agente de usuario `CaixamoduloclienteDIAG1` | Alertar |
| Proxy | Envíos a `/diag.php` y consultas a `/relay_public_internet.txt` | Alertar y revisar el equipo de origen |
| Red | Conexiones salientes al puerto 8880 de 82.153.205[.]224 | Alertar; revisar el uso actual de la IP antes de bloquear |
| Banca | Señales de control remoto, varios pedidos de código seguidos o una pausa larga antes de pagar a un destinatario nuevo | Confirmar el destinatario fuera de la computadora |

## Límites

No hay víctimas confirmadas ni transferencias en los archivos analizados. No se sabe cómo llegan las personas a la página de Caixa. No se atribuye el kit a una persona ni a un grupo conocido.
