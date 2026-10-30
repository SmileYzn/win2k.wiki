O tema GTK 3 inclui estilo para o **LightDM GTK Greeter**
(`Theme/Win2k/gtk-3.0/apps/lightdm-gtk-greeter.css`): caixa de login em relevo, campos
afundados e botões Win2k.

![Tela de login](https://raw.githubusercontent.com/SmileYzn/win2k/main/Screenshots/10-lightdm-greeter.png)

O instalador não configura a tela de login, porque ela pertence ao sistema e não ao usuário.
Instale o tema, os ícones e os cursores para **todos os usuários** e edite
`/etc/lightdm/lightdm-gtk-greeter.conf` (com `sudo`):

```ini
[greeter]
theme-name = Win2k
icon-theme-name = Win2k
cursor-theme-name = Win2k_Cursors
cursor-theme-size = 24
background = #396ea5
indicators = ~host;~spacer;~clock;~spacer;~session;~power
```

Ou use *Configurações › Configurações do LightDM GTK Greeter*.

Para mostrar o campo de usuário em vez da lista, como no "Fazer logon no Windows", acrescente
em `/etc/lightdm/lightdm.conf`, na seção `[Seat:*]`:

```ini
greeter-hide-users=true
```

## Ver sem sair da sessão

O LightDM tem um modo de teste que abre a tela de login numa janela, sem afetar a sessão
atual (precisa do pacote `xorg-server-xephyr`):

```sh
lightdm --test-mode
```
