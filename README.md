# Quality View — QV

**Protótipo educacional.** Como interpretar variações nas próprias respostas? Preencha o questionário com um perfil fictício e compare as dimensões no gráfico. Evite conclusões clínicas. Código sob [licença MIT](LICENSE).

**[Abrir o questionário](https://sidineyr.github.io/qv/)**

Aplicação web educativa para refletir sobre seis dimensões de bem-estar por meio de 24 perguntas, histórico local e visualização das respostas.

## Para que usar

Responda ao questionário, observe o painel e registre uma pergunta para refletir sobre a sua rotina. Os resultados descrevem as respostas e os critérios do aplicativo. Não constituem diagnóstico, avaliação clínica ou prova de validade psicométrica.

## O que está disponível

- index.html: questionário progressivo, com rascunho no navegador;
- dashboard.html: resultados, histórico local e exportação CSV;
- convertquestionario.py: conversão de rascunhos numerados em TXT para JSON, sem alterar o questionário publicado.

O site é estático e não exige etapa de build. O conversor tem testes próprios:

    python3 -m unittest discover -s tests -v

## Privacidade e acessos

As respostas e o histórico ficam no localStorage do navegador. A aplicação não envia essas respostas para análise em servidor. Limpar os dados do navegador pode apagar esse histórico; a exportação permite guardar uma cópia.

O carregamento do site usa a infraestrutura de hospedagem e um contador externo Hits. Esses serviços recebem dados técnicos da conexão, como endereço IP, e não recebem as respostas do questionário. O indicador mede carregamentos, não pessoas únicas, e conta desde 06/11/2026. O histórico do antigo VisitorBadge não foi transferido.

## Autoria e condições

Idealização, direção e decisões editoriais: **Sidiney Rodrigues**. Desenvolvimento assistido por OpenAI Codex, sob direção humana. A menção à tecnologia não representa parceria ou endosso. Consulte LICENSE e as indicações dos materiais.

## English

An educational reflection tool with 24 questions, six wellbeing dimensions, local history and CSV export. Results are descriptive and are not clinical diagnoses or evidence of psychometric validity. Responses stay in the browser; hosting and the Hits access counter receive technical connection data, not the answers.

## Español

Herramienta educativa de reflexión con 24 preguntas, seis dimensiones de bienestar, historial local y exportación CSV. Los resultados son descriptivos; no constituyen diagnóstico clínico ni evidencia de validez psicométrica. Las respuestas permanecen en el navegador; el alojamiento y el contador Hits reciben datos técnicos de conexión, no las respuestas.
