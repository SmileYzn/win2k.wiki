Os cursores ficam em `Cursor/Win2k_Cursors` e se chamam **Win2k_Cursors**. São os ponteiros
padrão do Windows 2000 (seta, ampulheta, texto, mão, redimensionamento etc.), no formato
Xcursor, com os nomes usados pelo X11, GTK e Qt.

## Escolher sem o instalador

```sh
xfconf-query -c xsettings -p /Gtk/CursorThemeName -s Win2k_Cursors
```

Ou em *Configurações › Mouse e touchpad › Tema*.

## Cursor errado em alguns aplicativos

Aplicativos Java (NetBeans, IntelliJ), Qt e outros que não usam as configurações do XFCE
seguem a variável `XCURSOR_THEME`. Se ela estiver definida com outro tema, por exemplo um
`Chicago95_Standard_Cursors` que sobrou de uma instalação anterior, esses aplicativos
continuam com o cursor antigo.

Verifique:

```sh
echo $XCURSOR_THEME
grep -n XCURSOR /etc/environment ~/.profile ~/.xprofile 2>/dev/null
```

Corrija trocando o valor para `Win2k_Cursors` ou removendo a linha (no `/etc/environment`
é preciso `sudo`). Depois saia e entre de novo na sessão. O instalador avisa quando encontra
`XCURSOR_THEME` com outro valor.
