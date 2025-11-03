## Propósito

Guia focado para ajudar agentes de IA a serem produtivos neste repositório: um jogo da cobrinha (`cobrinha.py`) implementado em Pygame. O arquivo usa identificadores e comentários em português.

## Visão geral

- Um jogo leve implementado em um único módulo: `cobrinha.py`.
- Principais responsabilidades no arquivo:
  - Constantes e configuração (tamanho da tela, cores, tamanho do bloco, FPS).
  - Funções utilitárias: `desenhar_cobra`, `exibir_texto`, `gerar_comida`.
  - Loop principal do jogo tratando eventos, movimento, colisões, desenho e lógica de reinício.
- Não há serviços, chamadas de rede ou módulos extras. Mudanças ficam locais ao `cobrinha.py` a menos que novos arquivos sejam adicionados.

## Como executar (Windows PowerShell)

1. Certifique-se que Python 3.x está instalado.
2. Instale a dependência: `pygame`.

```powershell
pip install pygame
python .\cobrinha.py
```

Observação: O script usa fontes do `pygame`; executar em CI sem interface gráfica falhará a menos que um display virtual seja usado.

## Padrões principais e exemplos concretos

- Movimento é implementado com `direcao` (tupla) e inserção da cabeça na lista `cobra`:
  - Para mudar o comportamento da velocidade, edite como `velocidade` é atualizada: atualmente aumenta em 3 cada vez que `pontuacao` alcança um múltiplo de 30.
- Lógica de colisão e game over:
  - Colisão com paredes ou próprio corpo define `game_over = True`.
  - Reinício usa tecla `R` e reseta globais: `cobra`, `direcao`, `comida`, `pontuacao`, `nivel`, `velocidade`, `tempo_inicio`, `game_over`.
- Geração de comida usa `gerar_comida()` que garante que nova comida não aparece sobre a cobra.

## Convenções específicas do projeto

- Nomes de variáveis e comentários em português (ex: `cobra`, `comida`, `pontuacao`, `tempo_inicio`). Mantenha consistência no texto da interface.
- App de arquivo único: prefira edições leves que preservem a estrutura principal, exceto ao refatorar intencionalmente em módulos.
- Texto da interface é renderizado diretamente com `fonte.render(...)`. Para mudar textos, atualize essas chamadas.

## Pontos de integração e dependências

- Dependência externa: apenas `pygame`. Sem arquivos de empacotamento (`requirements.txt`, `pyproject.toml`) ainda.
- Sem E/S além de display e teclado; sem interações com arquivos ou rede.

## Tarefas típicas que uma IA pode ser solicitada (e como abordar)

- Adicionar feature pequena (ex: som ao comer comida):
  - Adicione import para `pygame.mixer` e inicialize próximo ao `pygame.init()`.
  - Mantenha mudanças locais ao `cobrinha.py` e adicione comentário explicando recursos.
- Aumentar testabilidade ou refatorar em módulos:
  - Extraia funções puras (ex: `gerar_comida`, verificações de colisão) para novo módulo, mantendo comportamento do loop principal. Atualize imports e faça teste manual.
- Adicionar flags CLI ou arquivo de configuração:
  - Abordagem mínima: parse `sys.argv` no topo para permitir sobrescrever `LARGURA`, `ALTURA`, `FPS`.

## Casos de borda e segurança descobertos no código

- O jogo assume display disponível; executar em ambientes sem GUI falhará.
- `fonte = pygame.font.SysFont("arial", 20, bold=True)` depende de fontes do sistema; fallback pode ser necessário.

## Onde procurar padrões similares neste repo

- Fonte principal: `cobrinha.py` (toda a lógica). Não há outros módulos Python para referência.

## Exemplos de edições rápidas (copy-paste)

- Mudar FPS inicial de 15 para 20: edite `FPS = 15` para `FPS = 20`.
- Mudar pontos por comida de 10 para 5: substitua `pontuacao += 10` por `pontuacao += 5` e ajuste lógica de nível/velocidade.

## Ao fazer merge ou criar PRs

- Mantenha mudanças mínimas e execute o script localmente para verificar que não há regressões no gameplay.
- Se adicionar assets externos (sons, imagens), atualize este arquivo descrevendo os assets e como executar o jogo com eles.

## Perguntas para o dono do repo

- Deseja um `requirements.txt` ou CI para testes sem GUI?
- Alguma preferência de linguagem (português vs inglês) para novos comentários e variáveis?

---
Se desejar, posso: adicionar `requirements.txt`, converter o jogo em um pacote pequeno, ou refatorar o loop principal em funções e adicionar testes. Qual próximo passo você prefere?
