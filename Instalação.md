## Requisitos

| Pacote | Para quê | Obrigatório |
|---|---|---|
| XFCE 4.18 ou 4.20 | Ambiente de desktop (testado com xfce4-panel e xfwm4 4.20) | Sim |
| GTK 3 e GTK 4 | Aplicativos | Sim |
| Python 3 + PyGObject | Instalador e ferramentas (`python-gobject` no Arch, `python3-gi` no Debian/Ubuntu) | Sim |
| `xfconf-query` | Aplicar as configurações (vem com o XFCE) | Sim |
| `xfce4-panel-profiles` | Instalar o [[Painel]] Windows 2000 | Não |
| `libcanberra` (`canberra-gtk-play`) | [[Sons]] | Não |
| `polkit` (`pkexec`) | Instalar para todos os usuários | Não |
| `gtk-update-icon-cache` | Cache de ícones | Não |

## Pelo assistente

```sh
git clone https://github.com/SmileYzn/win2k.git
cd win2k
python3 Setup/win2k-installer.py
```

![Assistente](https://raw.githubusercontent.com/SmileYzn/win2k/main/Screenshots/06-instalador.png)

O assistente usa sempre o tema Win2k do projeto, mesmo que o sistema esteja com outro
tema. A janela do assistente pode ser arrastada pela barra de título azul.

1. **Bem-vindo.**
2. **Tipo de instalação**
   - *Operação:* instalar ou atualizar, ou remover componentes.
   - *Instalar para:* **somente para mim** (pasta pessoal, sem senha) ou **todos os usuários
     deste computador** (`/usr/share`, pede a senha de administrador numa janela do pkexec).
3. **Componentes.** Marque o que instalar. A coluna **Aplicar** ativa o componente no XFCE
   logo depois da cópia. A coluna **Situação** mostra onde cada um já está instalado.
4. **Pronto para instalar:** resumo do que será feito.
5. **Instalando:** barra de progresso. O botão **Detalhes** mostra o registro.
6. **Concluindo:** resultado. Em caso de erro, a mensagem e o registro aparecem aqui.

O componente **Painel** vem desmarcado porque substitui o painel atual. Antes de carregá-lo,
o instalador salva um backup do painel em uso.

## Onde cada componente é instalado

| Componente | Somente para mim | Todos os usuários |
|---|---|---|
| `theme` | `~/.themes/Win2k` | `/usr/share/themes/Win2k` |
| `icons` | `~/.local/share/icons/Win2k` | `/usr/share/icons/Win2k` |
| `cursors` | `~/.icons/Win2k_Cursors` | `/usr/share/icons/Win2k_Cursors` |
| `sounds` | `~/.local/share/sounds/Win2k` + `~/.config/autostart/` | `/usr/share/sounds/Win2k` + `/etc/xdg/autostart/` |
| `wallpaper` | `~/.local/share/backgrounds/Win2k` | `/usr/share/backgrounds/Win2k` |
| `menu` | `~/.local/share/win2k-menu` | `/usr/share/win2k-menu` |
| `panel` | perfil carregado pelo `xfce4-panel-profiles` | idem |

## O que "Aplicar" muda

| Componente | Configuração |
|---|---|
| Tema | `xsettings /Net/ThemeName`, `xfwm4 /general/theme`, `xfce4-notifyd /theme` e cópia do tema GTK 4 para `~/.config/gtk-4.0` |
| Ícones | `xsettings /Net/IconThemeName` |
| Cursores | `xsettings /Gtk/CursorThemeName` |
| Sons | `xsettings /Net/SoundThemeName` e `/Net/EnableEventSounds` |
| Papel de parede | `last-image` de todos os monitores e áreas de trabalho do xfdesktop |
| Menu Iniciar | `custom-menu` e `custom-menu-file` do plugin "Menu de aplicativos" |

Os valores anteriores ficam guardados em `~/.local/share/win2k-installer/state.json`.

## Linha de comando

```sh
python3 Setup/win2k-installer.py --list                      # componentes e onde estão instalados
python3 Setup/win2k-installer.py --install all               # tudo, só para o usuário atual
python3 Setup/win2k-installer.py --install all --system      # tudo, em /usr/share
python3 Setup/win2k-installer.py --install icons,sounds      # só alguns componentes
python3 Setup/win2k-installer.py --install all --with-panel  # inclui o painel
python3 Setup/win2k-installer.py --install theme --no-apply  # só copia, não ativa
python3 Setup/win2k-installer.py --uninstall all             # remove e restaura
```

Componentes: `theme`, `icons`, `cursors`, `sounds`, `wallpaper`, `menu`, `panel`.
`all` inclui todos menos `panel`.

Não rode o instalador com `sudo`: no modo `--system` ele mesmo pede a senha, e só a cópia
dos arquivos roda como root.

## Desinstalação

No assistente, escolha **Remover componentes**. Pela linha de comando, use
`--uninstall`. O instalador:

- devolve as configurações do XFCE ao valor anterior à primeira aplicação;
- restaura o `~/.config/gtk-4.0` original, ou o apaga se ele não existia antes;
- recarrega o painel salvo antes da instalação;
- remove os arquivos do modo escolhido (pasta pessoal ou `/usr/share`).

## Depois de instalar

- Alguns aplicativos abertos só mudam de aparência depois de reabertos.
- Os cursores podem exigir sair e entrar de novo na sessão.
- Veja [[Problemas conhecidos|Problemas-conhecidos]] se algo não ficar como nas capturas.
