O arquivo `Panel/win2k.tar.bz2` é um perfil do **xfce4-panel-profiles** com uma barra de
tarefas igual à do Windows 2000.

![Área de trabalho](https://raw.githubusercontent.com/SmileYzn/win2k/main/Screenshots/01-area-de-trabalho.png)

## Conteúdo

Da esquerda para a direita, numa barra de 28 px na parte de baixo da tela:

| Item | Plugin |
|---|---|
| Botão **Iniciar** | Menu de aplicativos, com o [Menu Iniciar](https://github.com/SmileYzn/win2k/wiki/Menu-Iniciar) do tema |
| Separador gravado e alça | Desenhados pelo tema no botão seguinte |
| Inicialização rápida | Mostrar área de trabalho, Gerenciador de arquivos, Navegador web, Mousepad, Galculator, Emulador de terminal |
| Separador gravado e alça | Desenhados pelo tema na lista de janelas |
| Botões das janelas | Botões de janelas, com o botão ativo afundado e quadriculado |
| Área de notificação | Bandeja do sistema, notificações, volume, energia, layout de teclado |
| Relógio | Relógio em moldura afundada |

## Instalar

Pelo instalador: marque o componente **Painel Windows 2000**. Ele salva o painel atual
antes e o devolve ao remover o componente.

À mão:

```sh
xfce4-panel-profiles load Panel/win2k.tar.bz2
```

O perfil aponta o botão Iniciar para `/usr/share/win2k-menu/win2k-start.menu`. Na instalação
só para o usuário, aplique também o componente *Menu Iniciar*, que corrige esse caminho.

## Separadores e alças

No Windows 2000, a Inicialização rápida e a lista de janelas começam com um separador
gravado e uma alça em relevo. Os separadores do XFCE não aceitam essa aparência, porque os
estilos "separador" e "alça" do plugin são desenhados por código. Por isso o tema coloca a
imagem `panel-handle*.png` na borda esquerda:

- do botão **Mostrar área de trabalho**, que no Windows 2000 também é o primeiro ícone da
  Inicialização rápida, com uma versão para o botão pressionado;
- da lista de janelas.

A alça acompanha esses dois plugins. Se o botão Mostrar área de trabalho for movido, ela vai
junto. As regras ficam em `Theme/Win2k/gtk-3.0/apps/xfce-panel-hacks.css`.

## Salvar o seu painel

Para atualizar o perfil do projeto com o painel atual:

```sh
xfce4-panel-profiles save Panel/win2k.tar.bz2
```

Revise o arquivo antes de publicar: lançadores podem conter caminhos da sua pasta pessoal.
