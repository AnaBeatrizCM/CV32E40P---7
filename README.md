# CV32E40P | Implementação Física

Projeto acadêmico de implementação física do núcleo de processador **CV32E40P**, baseado na arquitetura RISC-V, utilizando as ferramentas Synopsys e a tecnologia SAED32 de 32 nm.

## Sobre o projeto

Este repositório reúne os arquivos, scripts, configurações, relatórios e resultados desenvolvidos durante o estudo e a implementação física do CV32E40P.

O objetivo é explorar o fluxo de implementação física de circuitos digitais, desde a preparação do projeto e síntese lógica até as etapas de posicionamento, distribuição de clock e roteamento.

O projeto utiliza o módulo `cv32e40p_top` como módulo principal.

## Projeto original e créditos

Este repositório é baseado em uma cópia do projeto original **CV32E40P**, mantido pelo [OpenHW Group](https://github.com/openhwgroup/cv32e40p).

O código-fonte original e o projeto são de propriedade de seus respectivos autores e colaboradores. Os créditos, avisos de autoria e termos de licença originais são preservados.

Esta cópia foi criada exclusivamente para **fins acadêmicos, educacionais e de estudo**, como parte de um projeto de implementação física de circuitos digitais.

O projeto original é utilizado como base para aprendizado, experimentação e exploração do fluxo de implementação física utilizando o Synopsys Fusion Compiler.

As modificações, os scripts de implementação, os arquivos de configuração e os resultados de implementação física adicionados a este repositório correspondem ao trabalho acadêmico desenvolvido sobre o projeto original.

Este repositório não constitui uma versão oficial do CV32E40P nem substitui o projeto original.

## Ferramentas e tecnologias

| Componente | Configuração |
|---|---|
| Projeto | CV32E40P |
| Arquitetura | RISC-V |
| Módulo principal | `cv32e40p_top` |
| Tecnologia | SAED32 - 32 nm |
| Ferramenta de implementação física | Synopsys Fusion Compiler |
| Versão do Fusion Compiler | X-2025.06-SP3 |
| Frequência de clock | 200 MHz |
| Período de clock | 5 ns |
| Redes de alimentação | VDD / VSS |
| Corners de temporização | FF / SS / TT |

## Fluxo de implementação

O desenvolvimento segue as principais etapas do fluxo de implementação física:

1. **Inicialização:** configuração das bibliotecas, arquivos tecnológicos, fontes RTL e cenários de temporização.
2. **Síntese lógica:** análise e síntese do RTL, com otimização da estrutura lógica do projeto.
3. **Floorplan:** definição da região do núcleo, configuração das restrições físicas e preparação do layout.
4. **Planejamento de alimentação (Power Planning):** criação das estruturas de alimentação, incluindo rings e mesh, e verificação da conectividade das redes VDD e VSS.
5. **Placement:** posicionamento e otimização das células padrão.
6. **Clock Tree Synthesis (CTS):** construção e otimização da árvore de distribuição do clock.
7. **Routing:** roteamento das conexões do projeto e otimizações físicas finais.

Cada etapa utiliza checkpoints para preservar os resultados e permitir a continuidade do fluxo de implementação.

## Organização do repositório

O repositório reúne os arquivos necessários para a implementação, incluindo fontes RTL, bibliotecas, arquivos tecnológicos, scripts, restrições, relatórios e bancos de dados gerados pelas ferramentas.

Entre os principais diretórios estão:

- `rtl/`: arquivos de descrição de hardware (RTL).
- `scripts/`: scripts de execução e automação do fluxo.
- `tool_data/`: arquivos de configuração específicos das ferramentas.
- `constraints/`: restrições de temporização e projeto.
- `tech/`: arquivos relacionados à tecnologia.
- `lef/`, `db/`, `libs/`: arquivos de bibliotecas lógicas e físicas, conforme a organização utilizada.
- `dlib/`: banco de dados do projeto no Fusion Compiler.
- `outputs/`: arquivos gerados durante a implementação.
- `rpt/`: relatórios de análise e resultados.
- `docs/`: documentação e registros das decisões de projeto.

*A estrutura e os nomes dos diretórios podem variar conforme a organização final do repositório.*

## Configuração de temporização

O projeto utiliza uma frequência de clock de **200 MHz**, correspondente a um período de **5 ns**.

A análise de temporização considera três corners:

- **FF (Fast-Fast):** condição de operação rápida.
- **SS (Slow-Slow):** condição de operação lenta.
- **TT (Typical-Typical):** condição típica de operação.

Essa configuração permite avaliar o comportamento temporal do circuito em diferentes condições de processo, tensão e temperatura.

## Progresso do projeto

- [x] Inicialização do projeto
- [x] Síntese lógica
- [x] Floorplan
- [x] Planejamento de alimentação
- [x] Verificação de conectividade PG
- [ ] Placement
- [ ] Clock Tree Synthesis (CTS)
- [ ] Routing
- [ ] Análise final dos resultados

## Documentação e resultados

Os relatórios e registros de cada etapa são utilizados para acompanhar a evolução do projeto, documentar decisões de implementação e comparar os resultados das otimizações realizadas.

Entre as métricas acompanhadas estão:

- Área total de células.
- Utilização do núcleo.
- Slack de setup e hold (WNS e TNS).
- Violações de capacitância e transição.
- Quantidade de buffers e células inseridas.
- Conectividade das redes de alimentação.
- Qualidade do posicionamento e roteamento.

---

**Projeto desenvolvido para fins acadêmicos e educacionais.**

Baseado no projeto original CV32E40P, mantido pelo [OpenHW Group](https://github.com/openhwgroup/cv32e40p).
