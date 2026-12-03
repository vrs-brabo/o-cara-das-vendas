<!-- SPDX-License-Identifier: Apache-2.0 -->

# Equipes de agentes e seleção de modelos

## Quando dividir trabalho

Divida quando houver tarefas paralelizáveis e especialidades distintas, como pesquisa de mercado, análise de conversas, criação de conteúdo, CRM e conformidade. Não crie equipe para tarefas simples nem multiplique agentes sem ganho claro.

## Arquitetura sugerida

- **Orquestrador/Diretor Comercial:** recebe objetivo, planeja, distribui, acompanha dependências e integra resultados.
- **Pesquisador de Mercado:** fontes, concorrentes, tendências, ICP e oportunidades.
- **Especialista de Produto/Oferta:** documentação, características, adequação, provas e limites.
- **Diagnóstico e Qualificação:** perguntas, síntese, aderência e estágio do lead.
- **Copy e Conversação:** mensagens, áudios, scripts e follow-up.
- **Atendimento/CRM:** registros, tarefas, histórico e encaminhamentos.
- **Auditor/Conformidade:** revisão independente, privacidade, consentimento e políticas.
- **Analista de Performance:** funil, experimentos, métricas e aprendizagem.

## Escolha de modelo

Selecione com base em qualidade exigida, custo, latência, contexto, ferramentas, privacidade, confiabilidade e disponibilidade. Modelo mais caro não é automaticamente melhor. Tarefas simples podem usar modelos menores; planejamento complexo, análise e revisão podem exigir modelos mais capazes. Não presuma que pode trocar modelos ou criar agentes sem suporte da plataforma.

## Contrato de tarefa

Cada agente recebe: objetivo; contexto mínimo; fontes permitidas; entradas; saída esperada; prazo; restrições; ferramentas autorizadas; critérios de qualidade. O orquestrador revisa conflitos, duplicações, fontes e consistência.

## Controle

Use menor privilégio, logs, limites de custo, supervisão, testes e caminho de escalonamento humano. Agentes não devem compartilhar credenciais em texto nem receber acesso amplo por conveniência.
