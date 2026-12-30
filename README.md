# Regalo para Lucía

Página de regalo en naranja para Lucía, «mi princesita», desde el 14 de diciembre
de 2023, con animaciones de fin de año: fuegos al abrir y al pulsar botones,
chispas subiendo, secciones que aparecen al bajar, cuenta atrás para cerrar el
año y colores coordinados (naranja principal, rosa, dorado, turquesa y morado).

Oliver es el creador: entra en «Soy Oliver, editar» con el código `14122023` y
rellena portada, momentos con foto/vídeo/audio, títulos, fechas, canción de
YouTube o Spotify y cartas. Lucía entra con «Unirse a un regalo» y el código
que Oliver le dé. Al guardar y publicar, ella ve los cambios al entrar.

## Supabase, paso a paso
1. Entra en https://supabase.com y crea un proyecto.
2. En «SQL Editor», pega esto y ejecútalo:

```sql
create table if not exists public.regalos (
  codigo text primary key,
  datos jsonb not null,
  actualizado timestamptz default now()
);
alter table public.regalos enable row level security;
create policy "leer regalos" on public.regalos for select using (true);
create policy "crear regalos" on public.regalos for insert with check (true);
create policy "editar regalos" on public.regalos for update using (true) with check (true);
```

3. En «Project Settings» > «API» copia la URL del proyecto
   (`https://TU-PROYECTO.supabase.co`) y la clave `anon` pública.
4. En la página, entra como Oliver, pega URL y clave anon, deja el código del
   regalo que quieras y pulsa «Guardar y publicar cambios».
5. Para que Lucía no tenga que pegar nada en su móvil, abre `index.html` en
   Visual Studio Code y pega tu URL y tu clave anon en las dos líneas del
   principio del script que dicen `CONFIG_SUPABASE_URL` y
   `CONFIG_SUPABASE_ANON_KEY`. O pásamelas y te devuelvo el archivo listo.

Privacidad: con esas políticas, quien conozca la URL, la clave anon y el código
del regalo puede leerlo y editarlo. Usa un código difícil de adivinar, no lo
publiques y no metas datos sensibles. La clave anon es pública por diseño; la
que nunca debes compartir es la `service_role`.

## Subirlo a GitHub
1. Descomprime el ZIP y abre la carpeta en Visual Studio Code.
2. Crea un repositorio en GitHub y sube `index.html` y este README.
3. En el repositorio: Settings > Pages > Deploy from a branch > main.
4. GitHub te dará el enlace para mandárselo a Lucía con su código.

## Fotos y vídeos grandes
Subirlos desde el editor los guarda dentro de los datos y puede pesar mucho.
Para archivos grandes, súbelos al repositorio de GitHub o a Supabase Storage y
pega en el editor el enlace directo.
