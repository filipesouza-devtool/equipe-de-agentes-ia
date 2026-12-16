# Terceirização inteligente de agentes

Vale para qualquer projeto, não só canal de vídeos: chat principal, conteúdo, código, pesquisa, design e operação. A ideia é simples: **custo, qualidade e controle ao mesmo tempo**, sem transformar delegação em burocracia.

## 1. Roteador por tarefa

Antes de chamar um especialista, classifique a tarefa em quatro campos curtos:

| Campo | Pergunta | Exemplo |
|---|---|---|
| Tipo | Que cargo resolve? | imagem, copy, código, revisão, pesquisa |
| Risco | Se errar, o que quebra? | baixo interno, médio reversível, alto público |
| Prazo | Precisa agora ou pode esperar? | agora, hoje, lote |
| Custo máximo | Quanto pode gastar? | grátis, teto diário, modelo forte só com motivo |

Regra dura: **tarefa simples não usa modelo caro**. Resumo curto, formatação e classificação vão para o caminho barato. Modelo forte entra em decisão, código grande, texto público ou fato duvidoso.

O roteador deve ser leve: uma tabela de regras revisável, não um sistema gigante. Se rotear demorar mais que executar, simplifique.

## 2. Contrato de tarefa e de saída

Especialista não recebe a conversa inteira. Recebe um pacote mínimo:

- objetivo em uma frase;
- contexto indispensável, sem dado pessoal ou interno desnecessário;
- travas rígidas: o que não pode fazer;
- formato exato da saída;
- critério de aceite: como saber se ficou bom;
- fontes permitidas e o que fazer se faltar fonte.

Use o [template de contrato](../templates/contrato-de-tarefa.md). Saída fora do formato volta para correção ou é descartada; não vira retrabalho manual escondido.

## 3. Revisão cruzada por risco

Segundo olhar só onde importa:

- **Saída pública** (post, vídeo, README, página): revisão de fato, texto, link, conta e risco.
- **Risco alto** (publicar, apagar, gastar, mexer em conta): revisão antes de executar.
- **Interno e reversível**: segue direto, com checklist leve.

Cuidado: classificar errado uma saída pública como interna é o erro mais caro. Na dúvida, trate como pública.

## 4. Placar de especialistas

Nome famoso não é prova. Registre o que cada especialista realmente entrega, de forma simples: sucesso ou falha por tarefa, tempo, custo, erro e retrabalho. Use o [template de placar](../templates/placar-especialistas.md).

Em poucas semanas, o placar responde: quem acerta em cada cargo, quem demora, quem gera retrabalho e onde o gratuito basta. Não pontue com subjetividade; registre fato observável.

## 5. Biblioteca viva

- Prompt que funcionou vira **template versionado** (v1, v2...), com o motivo da mudança.
- Erro repetido vira **regra** na skill/checklist do cargo, na mesma execução em que foi descoberto.
- Ativo aprovado (personagem, cenário, layout, texto-base) é reutilizado antes de gerar novo.
- Template velho que ninguém usa é arquivado, não mantido por apego.

## 6. Fila e paralelismo

- Tarefas **sem dependência** podem andar em paralelo: pauta, arte e revisão de itens diferentes.
- Tarefa que depende da anterior espera: não revisar roteiro que ainda não existe.
- **Publicação é serial** e com conferência de conta, duplicidade e checklist.
- Paralelo demais em ferramenta gratuita vira fila, limite e bloqueio. Poucos itens por vez.

## 7. Teto e parada automática

Defina teto por projeto/dia e pare sem discutir quando aparecer:

- captcha ou verificação que só uma pessoa resolve;
- pedido de login, senha ou código;
- conta errada ou dúvida sobre qual conta é a certa;
- fato sem fonte confiável;
- limite da plataforma ou alerta de restrição;
- custo acima do teto combinado.

Parar uma tarefa não precisa travar o projeto inteiro: registre o bloqueio, siga com o que não depende dela e avise quem decide. Nunca contorne captcha, nunca peça código em chat e nunca insista em aba bloqueada.

## Ordem prática para começar

1. Roteador leve + contrato de tarefa.
2. Placar simples por especialista.
3. Paralelismo só onde não há dependência.

Isso melhora a operação sem aumentar custo. O resto é refinamento depois de medir.
