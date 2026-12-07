# Código Fonte

## Instruções de utilização

O Jogo do Urso foi desenvolvido na Game Engine **PlayCanvas** e roda direto no navegador. Não é necessário instalar nada.

### Como jogar

1. Acesse o link do jogo publicado: LINK_DO_JOGO
2. Use as **setas** ou **W A S D** para mover o urso.
3. Colete as **6 canecas** e desvie dos **barris**.
4. Cada barril tira **1 vida** (o urso tem 3).
5. Ao vencer ou perder, pressione TECLA para reiniciar.

### Como abrir o projeto para editar

1. Crie uma conta gratuita em https://playcanvas.com
2. Na sua página de projetos, importe o arquivo `jogo-do-urso.zip` desta pasta.
3. Abra o projeto no editor. Os scripts em JavaScript ficam na pasta `scripts` do projeto.

### Arquivos desta pasta

* `jogo-do-urso.zip`: projeto exportado do PlayCanvas (cena, scripts e modelos)
* `modelos/`: arquivos do Blender (urso, caneca e barril)

## Histórico de versões

### [1.0.0] - 07/12/26
#### Adicionado
* Cenário com urso, 6 canecas e barris
* Movimentação com setas e WASD
* Coleta de canecas e colisão com barris
* Sistema de 3 vidas e placar na tela
* Condições de vitória e derrota e reinício da partida
