# ODD Links

Página de links de Odd Enterprises (reemplazo propio de linktr.ee/odd.xyz).
HTML estático: `index.html`, fuentes Aileron en `fonts/`, imágenes y stickers en `img/`.

Para editar un link, cambiar el `<li>` correspondiente en `index.html`, hacer commit y push;
en cPanel → Git Version Control → odd-links → Pull or Deploy: "Update from Remote" y luego "Deploy HEAD Commit".
El repo se clona en ~/repositories/odd-links y `.cpanel.yml` copia los archivos a links.odd-enterprises.com (así la carpeta .git no queda pública).
