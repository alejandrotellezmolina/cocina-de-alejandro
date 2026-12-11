# La cocina de Alejandro: instrucciones para Claude

- Web publicada en https://recetas.tellezmolina.com. El VPS hace `git pull` de `main` cada 5 minutos, así que cada push a `main` se publica solo.
- Toda la web es `index.html`. Recetas en el array `R`; diario del Cooking lab live en `LABS` (cada apunte: `{d:'AAAA-MM-DD',h:'HH:MM',k,t,p,ch}`).
- Textos en español de España.
- **Siempre que se cambie algo**, actualizar el pie: `<span id="upd">última actualización: D de mes de AAAA, HH:MM</span>`, con la fecha y hora del cambio en horario de Madrid (Europe/Madrid).
- Comprobar la sintaxis del script antes de subir y avisar a Alejandro de que el cambio tarda unos 5 minutos en verse.
