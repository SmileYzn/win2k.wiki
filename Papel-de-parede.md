Os papéis de parede ficam em `Wallpaper/Win2k`:

| Arquivo | Tamanho |
|---|---|
| `win2k_01.png` | 2560×1440 |
| `win2k_02.png` | 1920×1080 |

Ao aplicar o componente *Papel de parede*, o instalador usa o primeiro arquivo da pasta em
ordem alfabética (`win2k_01.png`) em todos os monitores e áreas de trabalho.

Para trocar: *Configurações › Área de trabalho › Plano de fundo*, ou

```sh
xfconf-query -c xfce4-desktop -l | grep last-image     # lista os monitores
xfconf-query -c xfce4-desktop -p <propriedade> -s /usr/share/backgrounds/Win2k/win2k_02.png
```

## Ocultar os ícones da área de trabalho

Como nas capturas de tela:

```sh
xfconf-query -c xfce4-desktop -p /desktop-icons/style -s 0
```

O valor `2` mostra os ícones de arquivos de novo.
