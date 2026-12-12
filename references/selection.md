# Avaliação técnica e composição por ganho marginal

## 1. Admissibilidade e evidência

Use os filtros antes de comparar conjuntos. Uma candidata admissível é uma Agent Skill pública cuja identidade e `SKILL.md` completo foram confirmados, cujos recursos relevantes foram lidos, cujo papel está ligado a uma capacidade útil e cujos requisitos são viáveis no ambiente previsto. Verifique segurança e conflitos com a tarefa. Exclua quando falta evidência essencial, dependência é indisponível, risco grave não mitigado ou requisitos são contraditórios. Se o host é desconhecido e existe pré-requisito crítico verificável, só apresente como alternativa condicional, fora do núcleo incondicional, com condição e consequência; não a use para declarar cobertura garantida. Não confunda desconhecimento do host com incompatibilidade conhecida.

Avalie o mecanismo real, não a promessa. Classifique por dimensão como **sustentado**, **parcial**, **insuficiente** ou **não aplicável**, com arquivo/seção e consequência. Não some rótulos ordinais ou dê precisão artificial. Compare dimensões que podem mudar a decisão, considerando as demais ao menos em triagem.

| Dimensão | Evidência observável / decisão |
|---|---|
| Relevância | requisito/falha + mecanismo que atende; afinidade temática não basta |
| Qualidade instrucional | ações, condições, entradas/saídas claras, exceções, critérios de término |
| Profundidade | procedimento especializado, heurística ou metodologia pertinente em vez de conselhos genéricos |
| Confiabilidade | verificação, fontes, testes, critérios de aceitação, recuperação; distingue promessas de resultados |
| Robustez | casos difíceis, falhas, exceções, degradação segura; ausência de tratamento onde importa é ressalva |
| Eficiência | carga inicial, referências carregadas sob demanda, ferramentas, esforço e custos; não confunda tamanho com qualidade |
| Especialização | delta sobre baseline e demais skills; não recompense conhecimento genérico duplicado |
| Completude | recursos necessários acessíveis e suficientes para a responsabilidade, dependências transitivas |
| Compatibilidade | instruções globais, ativação, saídas, ordem, ferramentas, autoridade e interferência no conjunto |
| Portabilidade | formato, host, permissões, versões de dependências; restrições reais |
| Manutenção | integridade de arquivos, evidência de estabilidade/atividade e problemas relevantes; popularidade é auxiliar |
| Segurança | menor privilégio, acesso a dados, rede, execução, dependências e comportamento adversarial; grave não resolvido é veto |

Se documentação inclui benchmarks, examine tarefa, modelo, baseline, métrica, versão e limitações antes de citar. Resultados alheios não são experimentos próprios. Uma comparação documental estima adequação, não desempenho. Teste real somente se houver executor autorizado, ambiente isolado, dependências seguras e tarefa de teste independente que não execute o prompt-alvo. Use fixtures sem dados privados e sem efeitos externos; não execute scripts não confiáveis. Compare com/sem skill sob mesmas condições e registre modelo, casos, versões, tentativas e métricas. Se não houver esses meios, permaneça em análise documental. Não rebaixe uma skill só por não ter benchmark, mas não garanta ganho.

## 2. Modelo de composição

Defina baseline B = modelo + ferramentas e skills existentes que serão efetivamente usadas. Defina capacidades C como necessidades essenciais E e amplificadoras A com materialidade justificada. Uma capacidade pode exigir vários mecanismos (p.ex. coleta + validação); represente dependências. Para cada candidata registre:

`papel | capacidades/mecanismos | evidência | delta sobre B | dependências | custo de contexto/execução | incompatibilidades | incerteza`.

Uma capacidade conta como coberta somente se houver mecanismo adequado ao requisito, suas dependências forem viáveis e a ativação for possível. Não conte o mesmo mecanismo duas vezes. Distinga cobertura integral, parcial e ausente. Benefício material significa redução plausível de uma falha relevante, aumento substancial de qualidade/robustez ou entrega de capacidade que o baseline não atende; não inclui somente estilo, mais etapas, sinônimos ou volume. Compare efeitos concretos, não supostas porcentagens.

**Preferência de conjunto (não pontuação):** descarte conjuntos inviáveis; compare primeiro cobertura e qualidade nas capacidades essenciais, depois ganhos materiais adicionais versus custos e riscos. Se dois conjuntos preservam ganhos equivalentes e têm viabilidade comparável, prefira menos skills e menor carga/complexidade. Se houver trade-off real, explique o motivo da escolha e a condição que faria mudar. Não sacrifique capacidade crítica por uma skill a menos; não aceite uma pequena melhoria meramente especulativa para inflar o conjunto. O baseline vazio compete em igualdade.

## 3. Busca de conjuntos adaptativa

O problema se assemelha à cobertura de conjuntos com restrições, mas qualidade, sinergia e conflitos não são aditivos. Use seleção heurística qualitativa; não alegue ótimo matemático.

1. **Redução inicial:** agrupe por papel e mecanismos, descarte duplicatas/forks sem delta. Se A cobre pelo menos o que B cobre, com qualidade, custo, risco e compatibilidade não piores no contexto atual, B pode ser dominada; preserve B se houver uma combinação em que seu menor escopo, integração ou outro diferencial importe. Não faça poda apenas por cobertura nominal.
2. **Núcleo:** escolha alternativas promissoras para as necessidades essenciais ainda descobertas; acrescente amplificadoras apenas com delta material. Considere pares ou pequenos grupos com sinergia comprovável mesmo quando uma integrante isolada parece fraca (p.ex. validador que depende de saída de outro componente). Não use a baixa contribuição isolada como veto quando há papel habilitador necessário.
3. **Recombinação:** para escolhas importantes, mantenha alternativas reais até avaliar o conjunto. Explore substituição de uma por várias, várias por uma, troca de um grupo por outro e reordenação. Para pools pequenos, examine todas as combinações plausíveis se viável; para pools grandes, use alternativas por fase, fronteira de conjuntos não dominados e busca local, com registro de rotas não exploradas. Não escolha a primeira lista adequada. Para comparação importante, avalie as opções pelos mesmos critérios sem favorecer autor, posição, tamanho ou sua primeira escolha; se a preferência mudar ao inverter a ordem, reexamine a evidência.
4. **Compatibilidade:** aplique o protocolo abaixo antes e após qualquer troca.
5. **Ablação:** para cada integrante, remova-a conceitualmente e refaça a cobertura, qualidade, dependências e custos. Se não houver perda material, descarte; se houver, registre a perda específica. Se a remoção habilitar outra estratégia melhor, compare ambas. Teste também remoção em bloco ou substituição conjunta quando sinergias/redundâncias puderem mascarar a redução. Reitere até nenhum movimento investigado melhorar o conjunto. A ausência de melhora local não prova ótimo global.
6. **Fechamento:** revise capacidades essenciais e lacunas, confirme o delta de cada integrante e faça busca adicional dirigida se uma lacuna relevante ou hipótese de troca plausível permanecer dentro dos recursos. Registre alternativas descartadas e motivo. Não interrompa só porque a lista parece boa; também não faça pesquisa sem hipótese relevante. Se recursos terminarem, marque rotas não verificadas e conclusão parcial.

Exemplo hipotético (não são skills reais): A cobre planejamento e verificação superficial; B cobre planejamento com melhor método; C fornece validação especializada e depende de plano estruturado; D duplica B. O conjunto B+C é preferível se preservar cobertura e melhorar validação com custo justificável. A sozinha pode vencer se a tarefa não exigir validação especializada; D não entra sem contribuição exclusiva. Se B exigir um formato que C não aceita e a conversão não for permitida, B+C é inviável, mesmo que cada uma seja excelente.

## 4. Compatibilidade do sistema, não apenas pares

Para cada papel e par que compartilhe escopo, fase, recursos ou autoridade, compare as instruções reais. Para o conjunto inteiro, revise efeitos cumulativos e ciclos de dependências. Registre em uma matriz quando houver múltiplas skills:

| Relação | Evidência a examinar |
|---|---|
| Objetivos/critérios | qualidade, velocidade, rigor, entrega final, limites e não objetivos |
| Fluxo/ativação | gatilhos, passos obrigatórios, precedência, "sempre", "nunca", aprovações, execução imediata |
| Papéis e artefatos | responsabilidade exclusiva, entradas/saídas, formatos, proprietário de decisões |
| Ferramentas/ambiente | dependências, acesso, permissões, formatos, incompatibilidades de versão |
| Contexto e efeitos | tamanho, simultaneidade, carga acumulada, chamadas, alterações externas, instruções transversais |

Classifique como compatível, sobreposição útil (ex.: verificação independente), redundante, conflito resolvível ou conflito não resolvido. Para resolver, especifique regra/fase/limite concreto: quem atua, quando, o que recebe/produz, como o host evita dupla ativação, e cite evidência de que ambas permitem tal separação. Se ambas impõem regras globais incompatíveis ou o host carrega ambas sem controle de escopo, não proponha simplesmente "use em sequência". Substitua ou descarte uma. Não invente hierarquia de precedência que o host não garante. Quando viabilidade de escopo for incerta, não trate a solução como comprovada.

Em composições grandes, defina por fase: gatilho, entradas, skill responsável, saída verificável, verificador se necessário e condição de transição. Ative somente as necessárias naquela fase se o host suportar. Se exigir anexar todas simultaneamente, avalie essa configuração real e reduza ou declare inviabilidade. Não confunda uma biblioteca de opções de uso futuro com um conjunto simultâneo recomendado.

## 5. Contrato de saída e calibração

Para cada skill selecionada, responda à pergunta contrafactual: "Se removida, perde-se X porque o mecanismo Y não é coberto adequadamente por Z." Cite Y com arquivo/seção; diferencie fato observado e inferência. Se não puder completar com perda material, remova-a. Dependência habilitadora conta quando necessária ao ganho do conjunto. Informe limites de testes, fontes e versão. Evite scores decorativos, ranking por estrelas, garantia de perfeição, pesquisa exaustiva não realizada ou indicação de inexistência sem prova.

Uma conclusão vazia pode significar baseline suficiente, ausência de candidatas adequadas entre as investigadas, ou impossibilidade de validação; reporte a situação correta. Para parcial, especifique requisito não coberto, por quê e se o conjunto ainda vale a pena. Se o usuário pediu um ambiente específico, não apresente alternativas incompatíveis como instaláveis. Em caso de empate material, escolha o menor conjunto operacionalmente viável ou explicite a escolha condicionada ao host. Forneça alternativas somente quando a condição for decisiva.
