Situações em que o resultado pode não ficar como nas capturas, e como resolver.

## Aplicativos GNOME/libadwaita sem o tema

**Causa:** apps libadwaita ignoram o tema GTK escolhido e só leem `~/.config/gtk-4.0`.

**Solução:** aplique o componente *Tema* pelo instalador, ou copie à mão:

```sh
cp -r Theme/Win2k/gtk-4.0/. ~/.config/gtk-4.0/
```

Reabra o aplicativo. Repita a cópia sempre que atualizar o tema.

## Animações e barras de rolagem finas no GNOME

**Causa:** o tema pede menus sem animação e barras de rolagem sempre visíveis
(`gtk-4.0/settings.ini`). No XFCE isso funciona, mas no GNOME as configurações do próprio
GNOME têm prioridade sobre o tema, e os apps GTK 4 continuam animando e usando a barra fina.

**Solução:** no GNOME, desligue as duas opções:

```sh
gsettings set org.gnome.desktop.interface enable-animations false
gsettings set org.gnome.desktop.interface overlay-scrolling false
```

O instalador não faz isso, porque as opções valem para todo o GNOME, inclusive o GNOME Shell.

## Cursor antigo em apps Java, Qt e outros

**Causa:** a variável `XCURSOR_THEME` tem prioridade sobre o tema de cursor do XFCE.

**Solução:** veja [[Cursores]]. Em resumo: troque ou remova a linha `XCURSOR_THEME` em
`/etc/environment` e `~/.profile` e entre de novo na sessão.

## Seleção arredondada no Thunar

**Causa:** o Thunar 4.20 desenha o destaque da seleção por conta própria, fora do tema.

**Solução:**

```sh
xfconf-query -c thunar -p /misc-highlighting-enabled -n -t bool -s false
```

## Menu de contexto com fonte monoespaçada

**Causa:** no GTK, o menu de contexto herda o estilo do widget que o abre, por exemplo o
editor do Mousepad.

**Situação:** resolvido no tema (GTK 3 e GTK 4). Se ainda acontecer, reinstale o componente
*Tema* e reabra o aplicativo.

## "Falha ao carregar o menu de aplicativos"

**Causa:** o painel monitora o arquivo do menu Iniciar. Se ele sumir por alguns segundos,
por exemplo durante uma cópia manual que apaga a pasta antes de copiar, o plugin mostra o
erro.

**Solução:** feche o aviso e rode `xfce4-panel -r`. O instalador copia o menu em sequência
e reinicia o painel, então isso não acontece por ele.

## O botão Iniciar não usa o menu do tema

**Causa:** o plugin Menu de aplicativos não está com o arquivo personalizado, ou aponta para
`/usr/share/win2k-menu` numa instalação só para o usuário.

**Solução:** aplique o componente *Menu Iniciar* pelo instalador, ou veja
[[Menu Iniciar|Menu-Iniciar]].

## Sem sons

1. Confira se os sons de eventos estão ligados e o tema selecionado:

   ```sh
   xfconf-query -c xsettings -p /Net/EnableEventSounds
   xfconf-query -c xsettings -p /Net/SoundThemeName
   ```

2. Teste com `canberra-gtk-play -i bell`. Se aparecer "Sound disabled", os sons de eventos
   estão desligados; "Not found", o tema não está instalado.
3. Use `python3 tools/win2k-sounds.py` para testar evento por evento.

O som de esvaziar a Lixeira está no tema, mas o Thunar não emite esse evento.

## Alça do painel no lugar errado

**Causa:** a alça da Inicialização rápida é desenhada no botão Mostrar área de trabalho.

**Solução:** deixe esse botão como o primeiro item depois do Iniciar. Veja [[Painel]].

## Barra de título sem degradê no Openbox

**Causa:** o Openbox só aceita imagens `.xbm` nos botões e desenha o degradê com as cores
do próprio tema.

**Situação:** limitação do Openbox. O degradê existe, mas com as opções do Openbox.

## Meio pixel nos expansores do GTK 4

Em listas GTK 4 com linhas de altura ímpar (com grade, como no gtk4-widget-factory), o
`[+]`/`[−]` pode ficar meio pixel deslocado. É uma limitação de arredondamento do GTK 4.

## Cinnamon

O `cinnamon.css` herdado cita algumas imagens SVG que não existem em `panel-assets`. No
XFCE isso não tem efeito.
