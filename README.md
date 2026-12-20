# Equipe de Agentes de IA

Como montar um canal de vídeos curtos (TikTok, YouTube Shorts e Instagram Reels) terceirizando cargos para modelos de IA, com você como gerente do sistema.

Este repositório é um guia prático e sanitizado: método, arquitetura de cargos, prompts modelo e templates. Não é promessa de renda, não vende curso e não contém chave, conta ou dado pessoal de ninguém.

## A ideia em uma frase

Em vez de pedir tudo para "uma IA", você monta uma equipe: cada modelo recebe um cargo, uma missão, travas rígidas e um formato de saída. Você define regra, teto de custo, o que pode publicar sem você e o que para e te chama.

## Arquitetura de cargos

| Cargo | Faz | Ferramenta típica |
|---|---|---|
| Orquestrador | Coordena fila, prioridades e decisões | Você + modelo de texto forte |
| Tendências e pautas | Acha tema com demanda e gancho | Busca nas plataformas + modelo de texto |
| Roteirista | Escreve gancho, fato, virada e CTA | Modelo de texto |
| Gerador de ativos | Ficha de personagem, cenário, imagem-chave | Gerador de imagem |
| Designer/editor | Clipes, narração, legenda, capa | Gerador de vídeo + editor |
| Revisor | Checklist de fato, anatomia, legenda e metadados | Modelo com visão ou segunda opinião |
| Publicador | Agenda, publica, confirma link | Estúdios das plataformas |
| Analista | Lê retenção/envios e decide o próximo ciclo | Insights das plataformas |

Detalhe de cada cargo, autonomia e trava: [docs/papeis.md](docs/papeis.md)

## Terceirização inteligente

Cargo sozinho não basta. Para custo, qualidade e controle andarem juntos, a operação usa roteador por tarefa, contrato de saída, revisão cruzada por risco, placar de especialistas, biblioteca viva de templates, paralelismo só sem dependência e teto com parada automática. Vale para qualquer projeto, não só canal de vídeos.

Guia prático: [docs/terceirizacao-inteligente.md](docs/terceirizacao-inteligente.md) · Templates: [contrato de tarefa](templates/contrato-de-tarefa.md) e [placar de especialistas](templates/placar-especialistas.md)

## Estrutura atual

Depois de operar, o sistema ganhou máquina local a custo zero para o repetitivo, pesquisa com função e teto por ferramenta, transcrição local, base de conhecimento destilada, casos de avaliação por rotina e pacote anti-peso equilibrado para reduzir o limite do modelo principal sem derrubar qualidade.

Detalhe: [docs/estrutura-atual.md](docs/estrutura-atual.md)

## Governança e aprendizado

Operar de verdade cobrou governança enxuta: handoff separando **FATO** verificado de **SINAL** hipótese, veredito `confirm` antes de ação externa de identidade/custo/cadência/publicação pessoal, intenção→confirmada com leitura de volta, erro virando caso de avaliação + diff revisado, `status.md` por projeto como ponteiro, aprendizado semanal por lacuna com teto e skills externas como referência — nunca fonte da regra. Sugestão nova entra com amostra e autonomia gradual, conforme o dono aprova.

Guia prático: [docs/governanca-e-aprendizado.md](docs/governanca-e-aprendizado.md)

## Comece em 1 dia

1. Escolha um nicho estreito e um formato repetível. Exemplo deste guia: uma curiosidade por vídeo.
2. Crie contas separadas para o projeto e preencha a [ficha de identidade](templates/ficha-de-identidade.md).
3. Monte a biblioteca mínima: 1 ficha de personagem, 2 cenários, 1 template de edição.
4. Produza 1 vídeo seguindo o [passo a passo](docs/passo-a-passo-canal-dark.md).
5. Passe pelo [checklist do revisor](templates/checklist-revisor.md) antes de agendar.
6. Publique com marcação de IA, palavra-chave e hashtags específicas.
7. Depois de 48–72h, leia retenção e envios e decida: pauta irmã ou aposentar o formato.

## O que tem aqui

- [docs/papeis.md](docs/papeis.md) — cargos, missão, autonomia e travas
- [docs/terceirizacao-inteligente.md](docs/terceirizacao-inteligente.md) — roteador, contrato, revisão por risco, placar, biblioteca viva, paralelismo e parada automática
- [docs/estrutura-atual.md](docs/estrutura-atual.md) — terceirização por cargo, máquina local, pesquisa com teto, transcrição local, base de conhecimento, avaliação, anti-peso e travas
- [docs/governanca-e-aprendizado.md](docs/governanca-e-aprendizado.md) — handoff FATO x SINAL, `confirm` em ação externa, intenção→confirmada, erro→eval+diff, `status.md`, aprendizado semanal, skills externas como referência e autonomia gradual
- [docs/passo-a-passo-canal-dark.md](docs/passo-a-passo-canal-dark.md) — do tema ao vídeo publicado
- [docs/modelagem-e-tendencias.md](docs/modelagem-e-tendencias.md) — modelar vídeo em alta sem copiar
- [docs/custos-limites-e-riscos.md](docs/custos-limites-e-riscos.md) — custo honesto, limites gratuitos e riscos
- [prompts/prompts-modelo.md](prompts/prompts-modelo.md) — prompts prontos para adaptar
- [templates/](templates/) — roteiro, legenda/metadados, ficha de personagem, checklist e ficha de identidade

## Regras que não negociam

- **Marcação de IA sempre** onde a plataforma oferece. Não rotular pode restringir a conta.
- **Originalidade:** fato com fonte, roteiro com suas palavras, cenas geradas por você. Modelar formato não é copiar vídeo, áudio ou texto de outro criador.
- **Sem piloto automático cego:** agente sem checklist publica erro com confiança.
- **Contas separadas por projeto** e conferência da conta logada antes de publicar.
- **Chave só em cofre seguro**, nunca em repositório, prompt público ou print.

## Adaptar para outro nicho

Troque o assunto e mantenha o sistema: um fato/ideia por vídeo, gancho nos 2 primeiros segundos, prova visual do que a narração cita, CTA de comentário/envio e revisão antes de publicar. Funciona para ciência, história, finanças educativas, curiosidades de cidade, bastidores de profissão e tutoriais curtos.

## Licença

MIT. Use, adapte e monte o seu. Se ajudar, compartilhe o que aprendeu.
