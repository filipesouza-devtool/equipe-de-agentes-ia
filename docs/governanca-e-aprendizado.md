# Governança e aprendizado: handoff, confirmação e erro que vira trava

Atualização do sistema depois de operar de verdade. Só método reutilizável e sanitizado: sem conta, chave, dado pessoal, métrica privada ou exemplo com identificador real.

Arquitetura que não muda: **skill é fonte da regra, espaço/painel é estado, `status.md` é ponteiro resumido**. Documento externo e skill de terceiro são referência, nunca fonte da regra. Se duas fontes dizem a mesma coisa com palavras diferentes, a rotina lê uma, o chat lê outra e o sistema diverge.

## Handoff: FATO x SINAL

Passagem de bastão entre cargos, chats ou rotinas é curta (alvo: menos de 600 palavras) e separa o que foi verificado do que é hipótese:

- **FATO** — verificado em disco, saída de ferramenta ou leitura de volta, com caminho, link ou ID público quando existir.
- **SINAL** — hipótese, tendência, métrica de terceiro ou interpretação. Sinal orienta pauta e teste; nunca vira afirmação pública sem fonte própria conferida.

Formato mínimo do handoff: tarefa, escopo, FATO, SINAL, arquivos tocados, o que já foi feito (append-only, sem reescrever história), estado com hora, próximos passos com dono e trava externa pendente.

Pacote entre cargos segue contrato de tarefa: objetivo, cargo dono, risco, privacidade, entradas separadas em fato/sinal, ferramentas permitidas, saída com condição de pronto, forma de validar, orçamento incluindo tentativa descartada e condição de parada. Pacote mínimo **suficiente**: se o especialista teria que inventar ou perguntar o óbvio, expanda antes de delegar.

## Veredito antes de agir e `confirm`

Antes de ação externa, classifique:

| Veredito | Quando |
|---|---|
| allow | interno, reversível, dentro do fluxo já aprovado |
| route | outro cargo/especialista resolve melhor |
| suggest | vale propor, mas não executar ainda |
| **confirm** | identidade, custo, cadência, publicação em perfil pessoal ou apagar conteúdo do dono |
| escalate | bloqueio que só o dono resolve: login, código, captcha, conta errada |
| block | fato sem fonte, dado pessoal/interno, exceção de checklist |

Em `confirm`, o agente sugere com motivo, custo e risco e só executa após o sim do dono. Autorização é por fluxo aprovado + registro por ação, não um clique novo a cada passo rotineiro já delegado.

## Ação externa: intenção → confirmada

Publicar, agendar, enviar ou alterar algo fora do sistema segue duas fases:

1. **Intenção registrada** — o que vai fazer, onde, em qual conta/perfil conferido e com qual conteúdo aprovado.
2. **Confirmada só com leitura de volta** — link, ID ou estado lido no destino depois da ação.

Timeout ou erro sem resposta é **estado desconhecido**, não falha provada: confira o destino antes de repetir. Ação que não dá para verificar nunca se repete sozinha. É essa trava que evita duplicar publicação quando a primeira tentativa na verdade funcionou.

Taxonomia de erro simples: autenticação/cobrança para e escala; limite de taxa respeita espera; erro de formato corrige uma vez; timeout verifica antes de repetir. Especialista que falhar duas vezes troca de rota ou para e reporta, sem insistir e sem degradar de modelo em silêncio.

## Erro vira caso de avaliação + diff revisado

Falha não vira só conserto do caso. Cada erro relevante gera:

1. **Causa raiz** em uma frase;
2. **Trava** que impede repetir;
3. **Caso de avaliação** (entrada, esperado, falha que não pode voltar, critério de aceite, conferência barata), separando capability (sabe fazer) de regression (não quebrou o que funcionava);
4. **Proposta de diff exato** na skill do cargo dono, revisada antes de aplicar quando mexer em regra, identidade, custo ou cadência.

Depois de aplicar, veredito honesto com dado declarado: melhorou, sem mudança ou piorou. Piorou, reverte e registra. Exemplos em caso de avaliação são genéricos e sanitizados: nada de chave, custo nominal de conta real ou identificador de usuário.

## `status.md` por projeto

Projeto duradouro tem um `status.md` enxuto na pasta dele: só estado atual — fila, próxima ação, bloqueio, última execução conhecida e onde conferir o detalhe. Quem executa a rotina atualiza o `status.md` na mesma execução, junto do painel.

Status é ponteiro, não segunda verdade: regra mora na skill, detalhe e links moram no painel/registro do projeto. Se divergir, painel e skill vencem e o status é corrigido na hora. Nada de log longo nem métrica inventada no status.

## Aprendizado semanal por lacuna

Rotina semanal enxuta, com teto duro, para o sistema melhorar sem virar consumo de conteúdo:

- **3 lacunas por rodada**, uma por frente viva do projeto (por exemplo: conteúdo/retenção, presença pública, agentes/custo). Projeto novo entra como frente; projeto encerrado sai. O teto não sobe.
- Lacuna exige evidência: erro, métrica fraca, bloqueio ou caso falhando. Primeiro busca na base local; técnica já registrada não se reingere sem ângulo novo.
- Fonte renomada e curta: uma fonte principal + uma conferência por lacuna, legenda/texto oficial primeiro.
- Cada lacuna fecha **aplicada** (skill do cargo + base + caso de avaliação, na mesma execução), **descartada com motivo** ou **amostra para o dono** quando muda visual grande, identidade, custo ou cadência.
- No máximo **1 ideia boa por rodada** levada ao dono, com fonte, como ajuda, custo e risco. Se nenhuma, o relatório diz isso.

Aprendeu técnica de capa, roteiro, revisão ou interface? Entra na skill do cargo dono e a próxima execução já nasce com ela, sem o dono repetir instrução.

## Skills externas como referência

Skill, template ou repositório de terceiro entra como **referência consultada**, nunca como regra copiada inteira:

- Baixe seletivo, leia as instruções, extraia o delta útil e adapte ao contrato do projeto.
- Não rode script de terceiro sem autorização explícita na tarefa; ferramenta pesada (render, browser, build) só com gargalo provado e sim do dono.
- Antes de criar skill do zero, procure skill pronta no ecossistema e avalie risco, custo e manutenção.
- Padrão já aprovado pelo dono manda sobre sugestão genérica de skill externa; divergência vira amostra, não troca direta.

Usos que pagaram o custo aqui:

- **Humanizer** no roteiro/post antes do revisor, adaptado ao português, sem mudar fato, número, fonte, gancho ou CTA.
- **UI/UX** consultado antes de interface/painel: hierarquia mobile, contraste medido, alvo de toque e estado vazio.
- **Motion** decidido antes de codar: timing, easing e intenção da animação; animação suave respeitando movimento reduzido.
- **Criação de skill** com padrão consistente quando processo repetitivo vira skill do cargo.

## Sugestão com amostra e autonomia gradual

O agente pode e deve sugerir melhoria quando vir algo melhorável, sempre mostrando exemplo ou amostra para o dono aprovar antes de aplicar o que muda padrão visual, identidade, custo ou cadência.

Autonomia cresce com o gosto demonstrado nas aprovações, não presumida: interno e reversível o agente aplica e reporta; público ou risco alto ganha revisão cruzada e, quando a regra pede, o sim do dono. Correção do dono é aprendizado: entra na skill/playbook com causa raiz e trava, valendo para as próximas execuções sem ele repetir.

## Nascimento de projeto

Projeto novo já nasce com: ficha de identidade/contas, chat próprio se for duradouro, painel no padrão aprovado, `status.md`, skill do cargo e referência visual aprovada quando houver saída visual. Tarefa solta não ganha estrutura de projeto.
