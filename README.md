# SimsOfOdyn, espejo sin Cloudflare

Copia de https://simsofodyn.pages.dev publicada en GitHub Pages (https://edudino.github.io/simsofodyn/)
para cuando las operadoras bloquean Cloudflare durante el fútbol (LaLiga).

- Este repositorio solo tiene la web ya compilada: `.github/workflows/sync.yml` la copia cada 15
  minutos de la web en vivo cuando cambia. El código está en Edudino/ForeverSim (privado), y este
  README y el workflow salen de su carpeta `scripts/mirror/`.
- La web principal redirige sola al espejo cuando no carga (service worker), llevando los
  personajes guardados, y el espejo vuelve a la principal cuando acaba el bloqueo.
- La importación desde la armería no funciona en el espejo mientras dura el bloqueo.

Motor de simulación: [WoWSims Forever](https://github.com/wowsims/forever) (licencia MIT).
