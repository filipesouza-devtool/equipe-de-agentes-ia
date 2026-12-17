# Estrutura atual: terceirização, máquina local e travas

Atualização prática do sistema depois de operar de verdade. Sem conta, chave, dado pessoal ou métrica privada: só método reutilizável.

## Terceirização por cargo

O orquestrador decide, delega, revisa exceção e fala com o dono do projeto. Ele não faz trabalho repetitivo nem gera mídia no modelo principal se um especialista gratuito ou um script local resolve.

| Cargo | Especialista típico | Entrega |
|---|---|---|
| Designer | Modelo multimodal gratuito | Ficha, cenário, imagem-chave |
| Vídeo | Gerador de vídeo gratuito | Clipes a partir da imagem-chave |
| Copy/front-end | Modelo forte em escrita/código | Texto, interface, revisão de tom |
| Lógica/backend | Modelo de raciocínio | Estrutura, código, segunda opinião |
| Revisão/API | Modelo gratuito via API | Revisão, automação, teste |
| Pesquisa | Busca com fonte + extrator de página | Fato conferido e trecho limpo |
| Tendência | Ferramenta de outlier de vídeo | Modelagem de formato recente |

Especialista externo é consultivo, nunca autoridade. O orquestrador valida contra a regra do projeto, o checklist e o estado real antes de publicar.

## Máquina local a custo zero

Trabalho repetitivo roda local, sem consumir limite do modelo principal:

- transcrição com legenda existente primeiro e modelo local de fala em blocos quando não há legenda;
- edição determinística: corte, legenda, loudness, compressão e capa a partir do take aprovado;
- imagem: resize, compressão e duplicidade por hash;
- base de conhecimento: busca local por trecho, sem mandar arquivo inteiro para modelo;
- dados/texto: resumo de CSV/planilha, limpeza de transcrição e deduplicação;
- rotina: checagem de arquivo/link/fila e backup com manifesto.

Limite honesto: geração visual local sem GPU tende a ser lenta e abaixo do especialista gratuito. Voz local leve pode soar robótica. Qualidade manda: local economiza no repetitivo, especialista entra onde o olho e o ouvido percebem.

## Pesquisa com função e teto

Cada ferramenta de coleta tem função separada e teto explícito:

- **Busca com fonte** acha a página e o trecho relevante.
- **Extrator de página** abre página difícil ou com JavaScript e devolve texto limpo; usar com limite de páginas, não para busca comum.
- **Outlier de vídeo** serve para modelagem de tendência recente, com poucas chamadas por ciclo; nunca para transcrever vídeo, porque transcrição consome crédito e pode cobrar mesmo em timeout.

Regra de fonte: oficial manda em limite e regra de plataforma, praticante manda em tática, dado do próprio projeto manda na decisão.

## Base de conhecimento

Conteúdo de especialista vira conhecimento só depois de destilado:

1. legenda ou texto oficial primeiro;
2. transcrição local em blocos quando necessário;
3. extrair resumo próprio, regra acionável, exemplo, risco e onde aplica;
4. salvar por tópico acionável, com fonte e data;
5. atualizar a skill do cargo só quando virar regra reutilizável;
6. nunca salvar transcrição bruta de terceiro como conhecimento nem republicar trecho longo.

## Casos de avaliação

Cada rotina ganha casos reais: entrada, resultado esperado, falha conhecida que não pode voltar, critério de aceite e forma barata de conferir.

- **Capability** testa se o sistema sabe fazer.
- **Regression** testa se não quebrou o que já funcionava.
- Erro novo vira caso novo.
- Antes de mudar regra ou skill, rodar os casos da rotina afetada.

Exemplos genéricos de falha que viram caso: publicar duplicado após timeout, declarar ferramenta pronta sem teste real, usar crédito de tendência para transcrever, capa com texto duplicado, trocar voz final por voz local robótica e post sem pergunta final.

## Pacote anti-peso equilibrado

O custo pesado costuma ser o limite do modelo principal, não o crédito externo. Para reduzir sem derrubar qualidade:

- economizar no repetitivo e na leitura, não na decisão;
- tarefa interna reversível vai enxuta; saída pública ou risco alto mantém revisão cruzada;
- pacote de delegação mínimo **suficiente**: objetivo, contrato de saída, ferramentas, fronteiras e condição de parada, mais o contexto indispensável e um exemplo-limite;
- se o especialista teria que inventar ou perguntar o óbvio, expandir o pacote antes de delegar;
- checklist local confere forma e estado; fato, tom e risco seguem com revisor;
- corte que gerar retrabalho, falso alarme ou erro que passa é revertido e vira caso de regressão.

## Travas

Para e chama o dono do projeto em: identidade, foto, nome, usuário ou troca de conta; custo pago, plano, compra ou aumento de cadência; post em perfil pessoal sem aprovação; captcha, código, senha, chave ou conta errada; fato sem fonte; dado interno ou pessoal; apagar conteúdo dele; exceção de checklist.

Nesses temas o agente pode sugerir com motivo, custo e risco, mas só executa após o sim.

Teto operacional: um agente principal por rotina, auxiliar só se economizar de verdade, revisão cruzada só em saída pública ou risco alto, especialista que falhar duas vezes troca de rota ou para e reporta.
