O pacote de ícones fica em `Icon/Win2k` e se chama **Win2k**. É baseado no
[SE98](https://github.com/nestoris/Win98SE), com ícones do Windows 2000 e nomes extras para
aplicativos modernos.

- Cerca de 32 mil imagens PNG e 25 mil links simbólicos (um mesmo ícone atende vários nomes).
- Tamanhos de 16 a 64 px na maioria dos ícones, alguns até 160 px.
- Contextos: `actions`, `animations`, `apps`, `categories`, `devices`, `emblems`, `emotes`,
  `mimes`, `places`, `status`, `stock`, `tools`.
- Nomes extras para GTK 4 e libadwaita (`adw-*`, ícones simbólicos usados por apps GNOME).

## Galeria

A página [`Icon/icones.html`](https://github.com/SmileYzn/win2k/blob/main/Icon/icones.html)
mostra os 99 ícones principais em 48 e 16 px, separados em Lugares, Dispositivos,
Aplicativos, Tipos de arquivo, Ações e Estado. No GitHub o HTML aparece como código; para
vê-la como página, abra o arquivo no navegador depois de clonar o projeto.

Para gerar a galeria de novo depois de mudar o pacote:

```sh
python3 tools/icon-gallery.py
```

A lista de ícones da galeria fica em `SECTIONS`, no início do script.

## Escolher sem o instalador

```sh
xfconf-query -c xsettings -p /Net/IconThemeName -s Win2k
```

Depois de copiar o pacote à mão para `/usr/share/icons`, atualize o cache:

```sh
sudo gtk-update-icon-cache -f -t /usr/share/icons/Win2k
```

## Adicionar um ícone para um aplicativo

1. Descubra o nome do ícone do aplicativo: `grep ^Icon= /usr/share/applications/<app>.desktop`.
2. Crie links com esse nome apontando para um ícone existente em cada tamanho, por exemplo:

   ```sh
   cd Icon/Win2k/apps
   for s in 16 22 24 32 48 64; do ln -s gcolor2.png $s/nl.hjdskes.gcolor3.png; done
   ```

3. Reinstale o componente *Ícones*.

Cerca de 100 links do pacote estão quebrados, herdados do SE98. O GTK ignora esses nomes,
e o tema funciona normalmente.
