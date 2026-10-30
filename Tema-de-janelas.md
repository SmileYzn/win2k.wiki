O tema de janelas fica em `Theme/Win2k` e se chama **Win2k**.

![Widgets GTK3](https://raw.githubusercontent.com/SmileYzn/win2k/main/Screenshots/05-widgets-gtk3.png)

## O que cobre

| Pasta | Usado por |
|---|---|
| `gtk-2.0` | Aplicativos GTK 2 |
| `gtk-3.0` (+ links `gtk-3.22`, `gtk-3.24`) | Aplicativos GTK 3 e painel do XFCE |
| `gtk-4.0` | Aplicativos GTK 4 e libadwaita |
| `xfwm4`, `xfwm4_hidpi` | Bordas de janela do XFCE (a versão HiDPI tem tudo em 2×) |
| `openbox-3` | Openbox |
| `metacity-1` | Metacity / Marco |
| `cinnamon`, `gnome-shell` | Cinnamon e GNOME Shell |
| `xfce-notify-4.0` | Balões de notificação do XFCE |

## Detalhes do visual

- **Barra de título** em degradê: azul `#0A246A` → `#A6CAF0` na janela ativa, cinza
  `#808080` → `#C0C0C0` na inativa (xfwm4, Metacity e Openbox).
- **Botões em relevo**, campos e listas afundados, abas e molduras em estilo clássico.
- **Árvores** com expansores `[+]`/`[−]` no GTK 3 e no GTK 4.
- **Menus** com caixas de seleção e botões de opção do Windows 2000, também nos menus do GTK 4.
- **Menus de contexto** sempre com a fonte da interface, mesmo quando abertos por um editor
  com fonte monoespaçada (Mousepad).
- **GTK 4/libadwaita**: moldura de janela Win2k, diálogos (AdwDialog) com a mesma moldura,
  botões da barra de título em 24×24, trilha de controles deslizantes em sulco, amostras de
  cor em relevo.
- Texto monoespaçado (`.monospace`) nos widgets que pedem.

## Aplicativos GTK 4 e libadwaita

Apps libadwaita (GNOME Calculadora, Texto, etc.) **ignoram o tema GTK escolhido** e só leem
o CSS em `~/.config/gtk-4.0`. Ao aplicar o componente *Tema*, o instalador copia
`Theme/Win2k/gtk-4.0` para lá e guarda o que existia antes para a desinstalação.

Se você editar o tema à mão, sincronize de novo:

```sh
cp -r Theme/Win2k/gtk-4.0/. ~/.config/gtk-4.0/
```

## Escolher o tema sem o instalador

```sh
xfconf-query -c xsettings -p /Net/ThemeName -s Win2k
xfconf-query -c xfwm4 -p /general/theme -s Win2k
xfconf-query -c xfce4-notifyd -p /theme -s Win2k
```

Ou em *Configurações › Aparência* (estilo) e *Configurações › Gerenciador de janelas* (tema).

## Ajustes do Thunar

O Thunar 4.20 desenha a seleção com cantos arredondados por conta própria. Para ficar como no
Windows 2000:

```sh
xfconf-query -c thunar -p /misc-highlighting-enabled -n -t bool -s false
```
