O menu Iniciar fica em `Menu` e é um **arquivo de menu personalizado** para o plugin
**Menu de aplicativos** do painel do XFCE. Ele reproduz a ordem do menu Iniciar do
Windows 2000.

![Menu Iniciar](https://raw.githubusercontent.com/SmileYzn/win2k/main/Screenshots/02-menu-iniciar.png)

## Estrutura

```
Navegador web
Cliente de e-mail
Gerenciador de arquivos
Emulador de terminal
Galculator
Mousepad
─────────────────────
Programas          ▸   Acessórios, Desenvolvimento, Escritório, Gráficos, Internet,
                       Multimídia, Sistema, Outros...
Documentos         ▸   Pasta pessoal
                       ─────────────
                       Área de trabalho, Documentos, Downloads, Imagens, Músicas, Vídeos
                       ─────────────
                       Documentos recentes
Configurações      ▸   Painel de controle
                       Barra de tarefas e menu Iniciar
Pesquisar          ▸   Arquivos ou pastas...
                       Na Internet...
Ajuda
Executar...
─────────────────────
Fazer logoff...
Desligar...
```

| Item | Comando |
|---|---|
| Favoritos | Aplicativos preferidos do XFCE (navegador, e-mail, arquivos, terminal), Galculator e Mousepad. Eles não se repetem dentro de **Programas** |
| Programas | As categorias padrão do XFCE (mesmas regras de `/etc/xdg/menus/xfce-applications.menu`) |
| Documentos | `exo-open` nas pastas do usuário (`xdg-user-dir`), que acompanham o nome real de cada pasta; `thunar recent:///` |
| Painel de controle | `xfce4-settings-manager` |
| Barra de tarefas e menu Iniciar | `xfce4-panel --preferences` |
| Arquivos ou pastas... | `catfish` |
| Na Internet... | navegador padrão |
| Ajuda | documentação do XFCE (docs.xfce.org) |
| Executar... | `xfce4-appfinder --collapsed` |
| Fazer logoff... | Diálogo "Fazer logoff do Windows" (`Menu/win2k-logoff.py`). Em **Sim**, toca o som de logoff e encerra a sessão |
| Desligar... | Toca o som de logoff e abre o diálogo de sair do XFCE (`xfce4-session-logout`) |

## Configurar no painel

O instalador faz isso ao aplicar o componente *Menu Iniciar*. À mão:

1. Clique com o botão direito no botão **Iniciar** › **Propriedades**.
2. Marque **Usar arquivo de menu personalizado** e escolha
   `/usr/share/win2k-menu/win2k-start.menu` (ou `~/.local/share/win2k-menu/win2k-start.menu`
   na instalação só para o usuário).

A tecla Super (Windows) abre o menu se estiver ligada a `xfce4-popup-applicationsmenu` em
*Configurações › Teclado › Atalhos de aplicativos*.

## Personalizar

- Os atalhos próprios do menu ficam em `Menu/applications/win2k-*.desktop` e só aparecem
  nele.
- Os nomes dos submenus ficam em `Menu/desktop-directories/win2k-*.directory`.
- Para trocar um favorito, altere o nome do `.desktop` no `<Layout>` e no `<Include>` do
  topo de `win2k-start.menu`, e no `<Exclude>` da categoria onde ele também apareceria.
- Os caminhos `<AppDir>` e `<DirectoryDir>` são relativos à pasta do arquivo `.menu`.

## Whisker Menu

O tema também estiliza o Whisker Menu com a faixa vertical "Windows 2000 Professional"
(`gtk-3.0/assets/branding_W2K*.png`). A faixa não aparece no menu clássico, porque o plugin
Menu de aplicativos não permite estilizar o menu dessa forma.
