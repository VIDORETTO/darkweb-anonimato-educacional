# Guia geral — anonimato digital, deep web e análise defensiva

> ⚠️ **Escopo e segurança:** este é um documento educacional sobre privacidade, cibersegurança, OSINT e análise histórica. Ele não ensina a criar ou operar mercados ilegais, ocultar transações, burlar controles, evitar investigação, invadir sistemas ou acessar serviços ilícitos. Exemplos práticos usam cenários legítimos, dados sintéticos e fontes públicas.

Este guia consolida a documentação do repositório em um percurso único. Os capítulos separados continuam existindo para consulta rápida e aprofundamento:

- [Introdução](01-introducao.md)
- [Tecnologias de anonimato](02-tecnologias-de-anonimato.md)
- [OPSEC em contexto defensivo](03-opsec-e-praticas.md)
- [Casos históricos](04-casos-historicos.md)
- [Onde os controles falharam](05-onde-falharam.md)
- [Implicações éticas e legais](06-implicacoes-eticas.md)
- [Referências](07-referencias.md)
- [Metodologia e limitações](08-metodologia-e-limitacoes.md)
- [Glossário](glossario.md)

---

## Como usar este documento

Este texto funciona como:

1. **guia de entrada** para quem ainda não conhece o tema;
2. **resumo integrado** dos capítulos do repositório;
3. **material de aula ou estudo** com perguntas e exercícios seguros;
4. **referência editorial** para análise de casos públicos;
5. **checklist de qualidade** para novas contribuições.

A ordem recomendada é:

1. leia o [aviso legal e ético](../DISCLAIMER.md);
2. entenda os conceitos básicos;
3. aprenda a construir um modelo de ameaça;
4. estude tecnologias e limites, sem confundir privacidade com imunidade;
5. leia os casos históricos;
6. aplique a metodologia a fontes públicas;
7. revise ética, legislação e limitações antes de publicar qualquer análise.

O guia não substitui os documentos individuais. Quando uma seção apresentar apenas uma visão geral, o link correspondente aponta para o texto aprofundado.

---

## 1. Resumo executivo

### 1.1 Ideia central

Anonimato digital não é um botão nem uma propriedade absoluta. É uma relação entre:

- uma identidade ou ação;
- um conjunto de observadores;
- um modelo de ameaça;
- uma tecnologia;
- um contexto legal e operacional;
- o tipo de evidência disponível.

Uma ferramenta pode reduzir a exposição do endereço IP em uma camada e, ao mesmo tempo, deixar expostos outros elementos: horário, tamanho de arquivos, conta usada, dispositivo, linguagem, relacionamento entre pessoas, registros de provedor, comportamento financeiro ou erros humanos.

A pergunta correta não é:

> “Esta tecnologia torna alguém invisível?”

A pergunta correta é:

> “Que observador esta tecnologia pretende limitar, qual informação ela protege e quais riscos continuam existindo?”

### 1.2 Quatro conclusões para lembrar

1. **Privacidade e crime não são sinônimos.** Tor, criptografia e outras tecnologias são usadas legitimamente por jornalistas, pesquisadores, ativistas, empresas e pessoas comuns.
2. **Pseudônimo não é anonimato garantido.** Um identificador diferente do nome civil ainda pode ser correlacionado com hábitos, registros e evidências.
3. **Atribuição costuma ser cumulativa.** Investigações e análises sérias combinam fontes técnicas, humanas, financeiras, administrativas e públicas.
4. **A tecnologia não substitui governança.** Autorização, menor privilégio, proteção de dados, cadeia de custódia e revisão ética são tão importantes quanto a ferramenta escolhida.

### 1.3 O que este projeto estuda

O repositório examina:

- diferença entre deep web, dark web, anonimato e privacidade;
- propriedades gerais de Tor, onion services, VPNs, criptografia e criptoativos;
- limites de metadados, endpoints, infraestrutura e comportamento;
- casos históricos públicos e encerrados;
- padrões de falha úteis para defesa e prevenção;
- metodologia de pesquisa e verificação de fontes;
- implicações éticas, legais e sociais.

### 1.4 O que este projeto não estuda

O repositório não oferece:

- endereços de serviços ativos;
- instruções de instalação ou operação de infraestrutura ilícita;
- formas de ocultar dinheiro, autoria ou localização;
- seleção de provedores, carteiras ou ferramentas para evasão;
- técnicas de invasão, engenharia social ou coleta não autorizada;
- dados pessoais, credenciais ou material de exploração.

---

## 2. Fundamentos conceituais

### 2.1 Surface web, deep web e dark web

Os termos descrevem partes diferentes da internet e não devem ser usados como sinônimos.

| Termo | Definição de trabalho | Exemplo legítimo | O que não significa |
|---|---|---|---|
| Surface web | Conteúdo acessível e normalmente indexado por buscadores | site público de uma universidade | que todo o conteúdo seja confiável |
| Deep web | Conteúdo não indexado ou protegido por autenticação | intranet, prontuário, caixa de e-mail | que o conteúdo seja ilícito |
| Dark web | Serviços em redes ou camadas que exigem software ou configuração específica | canal de comunicação para fonte jornalística | que todo serviço seja criminoso |

A fronteira não é perfeitamente rígida. Um mesmo sistema pode conter uma página pública, uma área autenticada e uma API não indexada. O valor analítico está em explicar como o conteúdo é acessado e qual modelo de confiança existe.

### 2.2 Conceitos que costumam ser confundidos

| Conceito | Pergunta que responde | Exemplo |
|---|---|---|
| Privacidade | Quem pode observar ou usar uma informação? | reduzir exposição desnecessária de uma fonte |
| Confidencialidade | Como impedir que terceiros leiam o conteúdo? | criptografia de uma mensagem |
| Integridade | Como saber se o conteúdo foi alterado? | assinatura ou hash de um arquivo |
| Autenticidade | Como verificar origem ou autoria declarada? | chave pública, certificado ou cadeia de custódia |
| Pseudonimidade | A ação usa um nome diferente do civil? | publicação sob um nome editorial |
| Anonimato | A ação não pode ser associada com confiança a uma identidade dentro do modelo definido? | propriedade relativa a um conjunto de observadores |
| Rastreabilidade | Quais eventos podem ser relacionados ao longo do tempo? | auditoria de acesso a um documento |
| Segurança | Quais riscos são reduzidos e quais controles existem? | MFA, atualização, backup e resposta a incidentes |

Um sistema pode oferecer confidencialidade sem anonimato. Por exemplo, uma mensagem pode ser criptografada para impedir leitura por terceiros, mas o remetente, o destinatário e o horário ainda podem ser conhecidos pelo serviço ou pela rede.

### 2.3 Por que “anonimato” é relativo

Imagine três observadores:

- um usuário comum que vê apenas o conteúdo publicado;
- um administrador do serviço que vê registros internos;
- uma investigação autorizada com acesso a múltiplas fontes.

A mesma ação pode parecer anônima para o primeiro observador e ser correlacionável para os demais. Por isso, toda análise deve declarar:

1. quem é o adversário;
2. quais dados ele possui;
3. qual período de observação é possível;
4. qual ação está sendo protegida;
5. qual nível de confiança é suficiente.

### 2.4 Exemplo: uma jornalista protegendo uma fonte

Cenário legítimo:

- a jornalista recebe documentos sobre corrupção;
- a fonte teme retaliação;
- o objetivo é proteger a pessoa e verificar os documentos;
- a jornalista tem autorização editorial e segue regras de proteção de fonte.

Perguntas defensivas:

- o arquivo contém metadados ou histórico de edição?
- quem teve acesso ao material original?
- há uma forma segura de preservar a evidência sem expor a fonte?
- a publicação remove dados que não são necessários?
- existe orientação jurídica e editorial para o caso?

O objetivo é reduzir exposição indevida e preservar a integridade da informação. Não é criar um procedimento para esconder uma atividade criminosa.

---

## 3. Modelo de ameaça

### 3.1 O que é um modelo de ameaça

Um modelo de ameaça transforma uma preocupação vaga — “quero mais segurança” — em uma análise verificável.

Ele deve registrar:

- **ativos:** o que precisa de proteção;
- **adversários:** quem pode causar dano;
- **capacidades:** quais recursos o adversário possui;
- **superfícies:** onde a exposição pode ocorrer;
- **impactos:** o que acontece se houver comprometimento;
- **controles:** o que reduz probabilidade ou impacto;
- **riscos residuais:** o que continua possível.

### 3.2 Modelo mínimo

| Campo | Pergunta | Exemplo legítimo |
|---|---|---|
| Ativo | O que é sensível? | identidade de uma fonte |
| Adversário | Quem pode tentar obter isso? | criminoso, perseguidor ou agente não autorizado |
| Capacidade | O que esse adversário pode fazer? | phishing, acesso a conta ou correlação de dados públicos |
| Superfície | Onde existe exposição? | e-mail, dispositivo, arquivo e rede |
| Impacto | Qual seria o dano? | retaliação, fraude ou risco físico |
| Controle | Qual medida ajuda? | MFA, minimização e armazenamento protegido |
| Residual | O que ainda pode dar errado? | comprometimento do dispositivo ou erro humano |

### 3.3 Exemplo preenchido

**Cenário:** uma universidade pesquisa desinformação usando apenas posts públicos e dados sintéticos.

| Elemento | Decisão |
|---|---|
| Ativos | notas de pesquisa, identidades de estudantes e dados de acesso |
| Adversários | atacante externo, conta comprometida ou exposição acidental |
| Capacidades | phishing, malware, reutilização de senha e engenharia social |
| Superfícies | repositório, nuvem, notebooks, planilhas e e-mail |
| Impactos | exposição de estudantes, alteração de resultados e perda de confiança |
| Controles | MFA, menor privilégio, revisão por pares, backups e dados anonimizados |
| Residual | erro de classificação, fornecedor comprometido ou vazamento durante publicação |

Observe que o cenário é defensivo e autorizado. Não é necessário acessar fóruns, mercados ou sistemas de terceiros para estudar o problema.

### 3.4 Erros comuns ao modelar ameaças

#### Erro 1: começar pela ferramenta

Perguntar “qual ferramenta devo usar?” antes de definir o risco costuma gerar controles inadequados.

Melhor sequência:

1. defina o ativo;
2. defina o adversário;
3. defina o impacto;
4. escolha controles proporcionais;
5. teste e revise.

#### Erro 2: tratar o adversário como onipotente

Um modelo que assume que qualquer pessoa pode observar tudo não ajuda a priorizar. Descreva capacidades plausíveis e atualize o modelo quando novas informações surgirem.

#### Erro 3: esquecer o fator humano

Pessoas podem clicar em links, compartilhar arquivos errados, reutilizar credenciais, confiar em interlocutores ou ignorar políticas. Treinamento e processos são controles técnicos e organizacionais.

#### Erro 4: ignorar terceiros

Provedores de e-mail, hospedagem, armazenamento, dispositivos gerenciados e plataformas de colaboração têm seus próprios registros, políticas e riscos. A cadeia de confiança precisa ser explicitada.

---

## 4. Tecnologias de privacidade e seus limites

### 4.1 Tor e onion services

Tor é uma rede de comunicação projetada para reduzir a exposição direta da origem de uma conexão por meio de múltiplos relays. Onion services são serviços publicados dentro da rede Tor e possuem propriedades próprias de conexão, localização e disponibilidade.

Em nível conceitual, Tor pode ajudar a:

- reduzir a observação direta do endereço IP de origem;
- dificultar uma associação simples entre cliente e destino;
- oferecer um canal para serviços que precisam de localização protegida;
- apoiar usos legítimos de privacidade e resistência à censura.

Tor não garante:

- anonimato de identidade, conta ou dispositivo;
- autenticidade de um interlocutor;
- ausência de malware ou fraude;
- proteção contra erro de comportamento;
- proteção contra comprometimento do endpoint;
- imunidade a investigação autorizada;
- legitimidade da atividade realizada.

**Exemplo seguro:** uma organização de direitos humanos publica um canal de recebimento de denúncias. Ela ainda precisa verificar documentos, proteger fontes, limitar acesso, lidar com malware e cumprir a legislação aplicável.

**Pergunta defensiva:** qual parte do risco é de rede e qual parte é de identidade, dispositivo, conteúdo, pessoas ou governança?

Referência técnica: [Tor Project — Onion Services](https://community.torproject.org/onion-services/).

### 4.2 VPNs

Uma VPN cria um túnel entre o dispositivo e um provedor ou rede corporativa. Usos legítimos incluem:

- acesso remoto a recursos internos;
- proteção em redes públicas;
- conexão entre filiais;
- aplicação de políticas corporativas.

Uma VPN também muda o ponto de confiança. O provedor, a organização ou o gateway podem observar registros de conexão, horários, volume e metadados. “VPN” não deve ser tratado como sinônimo de anonimato.

**Exemplo defensivo:** uma empresa exige VPN para acesso a um painel interno. O controle só é eficaz se também houver MFA, autorização por função, atualizações, monitoramento e revogação de sessões.

### 4.3 Criptografia

Criptografia pode proteger:

- **confidencialidade:** impedir leitura por observadores sem a chave;
- **integridade:** detectar alterações;
- **autenticidade:** verificar uma origem ou assinatura;
- **disponibilidade indireta:** proteger backups contra acesso indevido.

Ela não resolve sozinha:

- endpoint infectado;
- chave exposta;
- destinatário malicioso;
- metadados;
- conteúdo falso ou manipulado antes da criptografia;
- obrigação legal de preservação ou divulgação.

TLS, PGP e mensageria com criptografia ponta a ponta têm modelos de confiança diferentes. O estudo deve sempre consultar documentação oficial e explicar qual propriedade está sendo usada.

### 4.4 Criptoativos e rastreabilidade

Criptoativos podem registrar transações em redes públicas ou privadas. Propriedades variam entre protocolos, carteiras, intermediários e jurisdições.

Para uma análise defensiva, é mais útil estudar:

- diferença entre pseudônimo e anonimato;
- permanência ou reversibilidade dos registros;
- correlação com contas, horários, dispositivos e serviços;
- riscos de fraude, roubo e perda de chave;
- requisitos legais e de conformidade.

Este documento não fornece instruções para ocultar valores, selecionar ativos ou contornar controles financeiros.

### 4.5 Metadados

Metadados são dados sobre uma comunicação ou arquivo. Exemplos:

- horário de criação e modificação;
- autor registrado;
- localização;
- dispositivo e software;
- tamanho e nome do arquivo;
- histórico de edição;
- relações entre mensagens e eventos.

Metadados podem ser essenciais para uma investigação legítima, mas também podem expor fontes, vítimas ou colaboradores. A regra defensiva é minimizar o que não é necessário e preservar o original quando a integridade da evidência for relevante.

### 4.6 Tabela de proteção e limite

| Tecnologia ou controle | Pode ajudar a proteger | Não garante |
|---|---|---|
| Tor | exposição direta da origem de rede em certos modelos | anonimato total ou endpoint seguro |
| VPN | túnel e acesso remoto controlado | ausência de registros ou anonimato |
| TLS | conteúdo em trânsito entre pontos compatíveis | dispositivo seguro ou destinatário confiável |
| Criptografia ponta a ponta | leitura por intermediários fora dos endpoints | proteção contra endpoint comprometido |
| MFA | uso de senha roubada | proteção se o segundo fator também for comprometido |
| Criptografia de disco | dados em dispositivo desligado ou bloqueado | segurança durante uso ou contra malware |
| Backup | recuperação após perda ou ransomware | integridade se o backup nunca for testado |
| Minimização de dados | impacto de um vazamento | risco zero ou apagamento de evidência necessária |

### 4.7 Modelo em camadas

```mermaid
flowchart TD
    A["Objetivo legítimo"] --> B["Modelo de ameaça"]
    B --> C["Tecnologia e limites"]
    C --> D["Metadados e endpoints"]
    D --> E["Governança e autorização"]
    E --> F["Revisão e resposta"]
```

A ordem importa: tecnologia sem modelo de ameaça tende a produzir falsa sensação de segurança.

---

## 5. OPSEC em contexto defensivo

### 5.1 OPSEC como processo

OPSEC, ou segurança operacional, não é um conjunto mágico de ferramentas. É um ciclo:

1. identificar informação sensível;
2. identificar quem pode explorá-la;
3. mapear como ela pode vazar;
4. aplicar controles;
5. observar sinais de exposição;
6. responder e aprender com o incidente.

Neste repositório, OPSEC significa proteger pessoas, sistemas e pesquisas legítimas. Não significa esconder atividade criminosa.

### 5.2 Antes da pesquisa

Antes de coletar ou analisar qualquer material:

- documente objetivo e autorização;
- defina o que não será coletado;
- escolha dados públicos, sintéticos ou devidamente consentidos;
- faça avaliação de risco;
- defina retenção e descarte;
- estabeleça quem revisará o resultado.

**Exemplo:** em vez de coletar perfis reais para uma aula sobre correlação, crie dez perfis sintéticos com nomes fictícios, horários artificiais e dados sem relação com pessoas reais.

### 5.3 Durante a coleta

- use menor privilégio;
- não autentique em sistemas de terceiros sem autorização;
- não baixe material ilegal ou desnecessário;
- registre fonte, data e contexto;
- preserve a distinção entre dado original e interpretação;
- interrompa a pesquisa se aparecer conteúdo sensível inesperado.

### 5.4 Durante o armazenamento

- mantenha controle de acesso;
- use autenticação forte;
- proteja dispositivos e backups;
- separe material de trabalho e material publicado;
- registre alterações importantes;
- evite replicar cópias sem necessidade.

### 5.5 Antes da publicação

Faça uma revisão de privacidade:

- há nome, e-mail, localização ou identificador desnecessário?
- o arquivo contém metadados?
- uma combinação de detalhes permite reidentificação?
- a fonte descreve fato, alegação ou decisão?
- o link é público, estável e legalmente apropriado?
- o exemplo pode ser transformado em instrução operacional?
- a publicação respeita direitos autorais?

### 5.6 Depois da publicação

- monitore correções e mudanças nas fontes;
- corrija o texto de forma transparente;
- responda a relatos de conteúdo inseguro;
- remova dados expostos indevidamente;
- registre a data e o motivo da atualização;
- reveja se o material continua proporcional ao objetivo.

### 5.7 Cadeia de custódia

Quando o objetivo for analisar uma evidência digital legítima, registre:

| Campo | Exemplo |
|---|---|
| Identificador | EVID-004 |
| Fonte | URL ou sistema autorizado |
| Coleta | 2026-08-25, 14:30 UTC |
| Responsável | pesquisador autorizado |
| Original | preservado sem edição |
| Cópia de trabalho | usada para anotações |
| Integridade | hash ou mecanismo institucional |
| Acessos | registro de quem abriu ou transferiu |
| Observações | limitações e contexto |

A cadeia de custódia não transforma uma informação em verdade. Ela ajuda a demonstrar como a informação foi obtida e preservada.

---

## 6. Como analisar um caso histórico

### 6.1 Comece pela pergunta

Uma análise forte não começa com uma história sensacionalista. Começa com uma pergunta delimitada.

Exemplos:

- Que promessa de privacidade o serviço apresentava?
- Que componentes dependiam de confiança centralizada?
- Como evidências técnicas e humanas se complementaram?
- O que uma organização legítima pode aprender sobre proteção de dados?
- Quais conclusões a fonte não permite tirar?

### 6.2 Monte uma linha do tempo

Separe:

- criação ou início documentado;
- expansão ou mudança relevante;
- investigação ou descoberta;
- intervenção, apreensão ou encerramento;
- processos e decisões posteriores;
- atualizações da fonte.

Não preencha lacunas com datas inventadas. Se uma fonte não fixa o início de um serviço, escreva “não estabelecido neste índice” ou “aproximado”.

### 6.3 Classifique as afirmações

| Categoria | Significado | Linguagem recomendada |
|---|---|---|
| Fato documentado | a fonte afirma e contextualiza | “o documento registra...” |
| Alegação | acusação, denúncia ou hipótese processual | “segundo a acusação...” |
| Decisão | resultado judicial ou administrativo | “a decisão determinou...” |
| Inferência | interpretação do projeto | “uma leitura defensiva possível é...” |
| Incerteza | informação incompleta ou conflitante | “a fonte consultada não permite concluir...” |

Essa distinção evita transformar um comunicado institucional em prova universal ou uma hipótese em fato.

### 6.4 Cartão de caso

Use este modelo para novos casos:

| Campo | Conteúdo |
|---|---|
| Nome público | nome pelo qual o caso é identificado |
| Período | datas documentadas ou qualificadas |
| Jurisdições | países ou instituições relevantes |
| Tipo de serviço | descrição histórica de alto nível |
| Tecnologias mencionadas | somente conceitos necessários |
| Intervenção | encerramento, apreensão, decisão ou status |
| Foco defensivo | lição para segurança ou governança |
| Fonte primária | documento oficial ou processo |
| Limitações | o que a fonte não permite afirmar |
| Risco editorial | detalhes que não devem ser reproduzidos |

### 6.5 Exemplo sintético de cartão

**Caso:** Plataforma fictícia Aurora  
**Período:** 2022–2024, conforme relatório institucional  
**Pergunta:** como a centralização afetou a continuidade e a exposição de dados?  
**Fato documentado:** o relatório descreve interrupção do serviço e apreensão de servidores.  
**Inferência defensiva:** concentração de administração e infraestrutura aumentou o impacto de um único evento.  
**Limitação:** o relatório não permite atribuir toda a atividade a uma pessoa específica.  
**Publicação segura:** discutir centralização, preservação e governança sem publicar endereços, credenciais ou procedimentos.

---

## 7. Casos históricos documentados

Os quatro casos abaixo são apresentados em nível histórico e defensivo. Para a análise detalhada, consulte [04 — Casos históricos](04-casos-historicos.md) e as fontes primárias.

### 7.1 Silk Road

O Silk Road foi um mercado ilícito associado à rede Tor e a pagamentos em Bitcoin. O Departamento de Justiça dos Estados Unidos informa que a operação ocorreu entre 2011 e 2013 e que Ross Ulbricht foi sentenciado em 2015.

**Lições defensivas:**

- uma camada de privacidade de rede não elimina evidências de administração;
- conteúdo público, relações, infraestrutura e registros financeiros podem se complementar;
- a escala de uma plataforma aumenta dependências e pontos de falha;
- o uso de tecnologia legítima não torna legítimo o uso da plataforma.

Fonte: [DOJ — Ross Ulbricht sentenciado](https://www.justice.gov/usao-sdny/pr/ross-ulbricht-aka-dread-pirate-roberts-sentenced-manhattan-federal-court-life-prison).

### 7.2 AlphaBay

O AlphaBay foi descrito pelo DOJ como um dos maiores mercados ilícitos online até sua interrupção em 2017. A operação envolveu autoridades de diversos países e a prisão do administrador Alexandre Cazes na Tailândia.

**Lições defensivas:**

- escala e centralização ampliam dependência de pessoas, servidores e processos;
- investigações internacionais podem conectar dados de jurisdições diferentes;
- registros financeiros e ativos físicos podem contextualizar evidências digitais;
- uma denúncia deve ser descrita como denúncia, preservando o status processual.

Fonte: [DOJ — AlphaBay encerrado](https://www.justice.gov/archives/opa/pr/alphabay-largest-online-dark-market-shut-down).

### 7.3 Hansa Market

A Europol descreve que autoridades neerlandesas assumiram o controle do Hansa em junho de 2017 sob autorização judicial, observaram a atividade por um período e encerraram o mercado em julho do mesmo ano. A data inicial de criação não é fixada neste índice.

**Lições defensivas:**

- plataformas aparentemente confiáveis podem sofrer comprometimento administrativo;
- supervisão, autorização e cadeia de custódia são essenciais em operações de investigação;
- migração de usuários entre plataformas pode transportar riscos e evidências;
- para pesquisadores, “estar acessível” não significa “ser seguro ou legítimo”.

Fonte: [Europol — operação coordenada](https://www.europol.europa.eu/media-press/newsroom/news/massive-blow-criminal-dark-web-activities-after-globally-coordinated-operation).

### 7.4 Wall Street Market

O DOJ anunciou em 2019 acusações contra três cidadãos alemães que, segundo a denúncia, administravam o Wall Street Market. O comunicado descreve investigação internacional e uso do serviço para comércio de bens ilícitos.

**Lições defensivas:**

- administração, hospedagem, registros e fluxos financeiros podem formar evidências complementares;
- uma plataforma distribuída ainda depende de pessoas e fornecedores;
- acusações devem ser separadas de condenações e fatos definitivamente estabelecidos;
- o caso é útil para estudar cooperação entre países e preservação de dados.

Fonte: [DOJ — acusações relacionadas ao Wall Street Market](https://www.justice.gov/archives/opa/pr/three-germans-who-allegedly-operated-dark-web-marketplace-over-1-million-users-face-us).

### 7.5 Comparação segura

| Caso | Encerramento | Principal lente defensiva |
|---|---:|---|
| Silk Road | 2013 | limites da promessa de anonimato |
| AlphaBay | 2017 | escala, centralização e cooperação |
| Hansa Market | 2017 | supervisão e infiltração autorizada |
| Wall Street Market | 2019 | infraestrutura e investigação internacional |

A comparação não deve produzir um ranking de “melhores” ou “piores” técnicas de ocultação. O propósito é mostrar que segurança depende de contexto, governança, pessoas, evidências e limites.

---

## 8. Onde os controles falham

### 8.1 Correlação de identidade

Pseudônimos podem ser relacionados a pessoas por combinações de:

- linguagem e horários;
- contas e relações;
- dispositivos e arquivos;
- registros administrativos;
- documentos públicos;
- padrões de comportamento.

A lição defensiva não é “como evitar cada pista”. É reduzir coleta desnecessária, proteger contas, revisar exposição e evitar conclusões com base em uma única correlação.

### 8.2 Centralização

Um sistema pode usar uma rede distribuída e ainda depender de:

- administrador;
- painel;
- provedor;
- backup;
- banco de dados;
- sistema de pagamento;
- regras internas;
- moderadores.

Pergunta para defensores:

> Qual componente único pode causar interrupção, vazamento ou perda de integridade?

### 8.3 Infraestrutura

Servidores, registros, DNS, backups, endpoints e integrações criam superfícies técnicas. Para uma organização legítima:

- retenha somente o necessário;
- documente políticas;
- limite acesso administrativo;
- monitore alterações;
- teste restauração;
- tenha resposta a incidente.

### 8.4 Metadados

Metadados podem ser mais reveladores que o conteúdo principal. Um arquivo aparentemente “limpo” pode conter autor, localização, versão, horário ou histórico.

Exemplo editorial:

- versão insegura: publicar um documento original com nome de usuário, comentários e localização;
- versão segura: preservar o original em ambiente autorizado, publicar uma cópia revisada e explicar a metodologia de preservação.

### 8.5 Pessoas e confiança

Nenhuma arquitetura elimina:

- erro;
- coerção;
- fraude;
- conflito;
- abuso de privilégio;
- interlocutor malicioso;
- falha de treinamento.

Controles organizacionais úteis:

- separação de funções;
- revisão independente;
- acesso por necessidade;
- MFA;
- trilhas de auditoria;
- canal privado para reportar abuso.

### 8.6 Cooperação entre jurisdições

Casos internacionais exigem cuidado adicional:

- qual lei autoriza a coleta?
- quem é responsável pela evidência?
- como a transferência é registrada?
- há diferença entre comunicado, denúncia e decisão?
- dados de terceiros foram minimizados?

O projeto não oferece aconselhamento jurídico. Em pesquisa real, envolva autoridade institucional e orientação profissional.

---

## 9. Ética, direitos e legislação

### 9.1 Privacidade versus segurança

Privacidade pode proteger:

- jornalistas e fontes;
- ativistas e dissidentes;
- pacientes e clientes;
- empresas e segredos comerciais;
- pessoas sob risco de perseguição;
- usuários comuns contra vigilância excessiva.

A segurança pública também precisa investigar fraudes, exploração, violência e crimes digitais. A posição responsável é compatibilizar os dois objetivos por meio de:

- necessidade;
- proporcionalidade;
- autorização;
- supervisão;
- transparência;
- devido processo;
- minimização de dados.

### 9.2 Princípios para publicar

Antes de incluir um detalhe, pergunte:

1. ele ajuda a responder à pergunta educacional?
2. é necessário manter o detalhe exato?
3. existe risco de reidentificação ou dano?
4. a fonte é pública e verificável?
5. a redação distingue fato, alegação e inferência?
6. há uma forma mais geral de explicar a mesma ideia?

Se a resposta for “não” ou “talvez”, prefira remover, generalizar ou pedir revisão.

### 9.3 Brasil e outras jurisdições

Proteção de dados, crimes informáticos, interceptação, prova digital, direitos autorais e cooperação internacional variam por país e mudam com o tempo. No Brasil, consulte as páginas oficiais da [ANPD](https://www.gov.br/anpd/pt-br) e o texto atualizado da [LGPD](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm).

Este repositório não é parecer jurídico. Uma fonte oficial também deve ser lida no contexto de sua data, finalidade e status processual.

---

## 10. Metodologia de pesquisa

### 10.1 Hierarquia de fontes

| Nível | Fonte | Uso |
|---|---|---|
| 1 | decisão, processo, comunicado ou relatório oficial | fatos processuais e cronologia |
| 2 | documentação técnica oficial | propriedades e limitações de tecnologia |
| 3 | artigo acadêmico revisado por pares | contexto, método e comparação |
| 4 | jornalismo profissional | contexto e apuração adicional |
| 5 | resumo ou postagem | ponto de partida, nunca base única |

Uma fonte primária não é automaticamente completa ou neutra. Ela registra uma perspectiva e precisa ser lida com contexto.

### 10.2 Matriz de afirmações

Antes de publicar, mantenha uma matriz como esta:

| ID | Afirmação | Fonte | Tipo | Confiança | Limitação |
|---|---|---|---|---|---|
| C-01 | o serviço foi encerrado em 2017 | comunicado oficial | fato documentado | alta | comunicado não substitui todo o processo |
| C-02 | a centralização aumentou o impacto da intervenção | análise do projeto | inferência | média | depende do desenho da infraestrutura |
| C-03 | a data de criação não está estabelecida | conjunto de fontes | incerteza | média | pode existir documentação não consultada |

Essa matriz evita que uma interpretação seja escrita com a mesma certeza de um fato documentado.

### 10.3 Registro de referência

Para cada fonte, registre:

- título;
- autor ou instituição;
- data de publicação;
- URL;
- data de acesso;
- tipo de fonte;
- afirmações sustentadas;
- limitações;
- status da página.

### 10.4 Verificação de links

Verifique:

- se o domínio é o esperado;
- se o protocolo é HTTPS quando disponível;
- se a página corresponde ao título;
- se a data e o conteúdo fazem sentido;
- se a URL não aponta para serviço ilícito ativo;
- se a citação não depende de copiar trechos extensos.

Quando um link quebrar, procure a página oficial arquivada ou substitua por uma fonte equivalente. Registre a mudança no changelog quando ela afetar uma conclusão.

### 10.5 Como lidar com conflitos

Quando duas fontes divergem:

1. compare a data;
2. compare o status processual;
3. verifique se falam do mesmo evento;
4. observe se uma apresenta alegação e outra decisão;
5. mantenha a divergência explícita;
6. não escolha a versão mais dramática só por ser mais fácil de contar.

---

## 11. Exemplos práticos e seguros

### 11.1 Exemplo A — proteção de uma fonte jornalística

**Objetivo:** reduzir exposição da fonte e preservar documentos.

**Passos defensivos:**

1. definir autorização, finalidade e equipe;
2. receber somente o material necessário;
3. proteger o dispositivo e o armazenamento;
4. registrar a origem sem espalhar dados pessoais;
5. verificar autenticidade e contexto;
6. revisar metadados antes da publicação;
7. consultar orientação jurídica e editorial;
8. publicar apenas o que serve ao interesse público.

**O que não fazer:**

- publicar o arquivo original sem revisão;
- compartilhar a identidade da fonte em canais abertos;
- coletar dados pessoais “por precaução”;
- acessar sistemas indicados pela fonte sem autorização;
- transformar o relato em instrução para outras pessoas.

### 11.2 Exemplo B — aula de análise de metadados

**Objetivo:** demonstrar que arquivos podem carregar informações além do conteúdo.

**Forma segura:**

- gerar imagens e documentos fictícios;
- inserir metadados artificiais;
- ensinar como identificar campos de autor, data e software;
- remover os metadados da cópia de publicação;
- nunca usar documentos de vítimas ou pessoas reais sem consentimento.

**Perguntas para a turma:**

- qual informação era necessária?
- qual informação poderia causar dano?
- o original deveria ser preservado?
- como documentar a transformação?
- qual seria o risco de publicar o arquivo inteiro?

### 11.3 Exemplo C — avaliação de segurança de uma empresa

**Objetivo:** revisar controles de acesso remoto.

**Escopo autorizado:**

- ativos listados no contrato;
- janela de teste;
- contas de laboratório;
- dados sintéticos;
- canal de reporte;
- critérios de interrupção.

**Resultado esperado:**

- riscos classificados;
- evidências minimizadas;
- recomendações de MFA, menor privilégio e atualização;
- nenhuma exploração fora do escopo;
- relatório que não exponha credenciais ou detalhes reutilizáveis por atacantes.

### 11.4 Exemplo D — comparação entre redações

**Redação arriscada:**

> “O erro foi usar a combinação específica de ferramentas A, B e C; quem repetir a separação correta poderá evitar identificação.”

**Redação defensiva:**

> “O caso mostra que uma tecnologia de privacidade não elimina correlação entre identidade, comportamento, infraestrutura e evidências públicas. A análise não reproduz procedimentos ou combinações operacionais.”

A segunda redação preserva a lição sem fornecer um roteiro de evasão.

---

## 12. Exercícios de estudo

Todos os exercícios abaixo usam fontes públicas, dados sintéticos e ambientes autorizados.

### Exercício 1 — classificar conceitos

Classifique cada afirmação como privacidade, confidencialidade, integridade, autenticidade, pseudonimidade ou rastreabilidade:

1. “O arquivo não pode ser lido por quem não possui a chave.”
2. “O documento foi assinado por uma chave verificável.”
3. “O autor usa um nome editorial.”
4. “O sistema registra quem abriu o documento.”
5. “A rede reduz a exposição direta da origem.”
6. “O hash mudou depois da transferência.”

**Gabarito orientativo:**

1. confidencialidade;
2. autenticidade;
3. pseudonimidade;
4. rastreabilidade;
5. privacidade;
6. integridade.

Algumas respostas podem ter mais de uma dimensão. Explique o motivo em vez de tratar a classificação como absoluta.

### Exercício 2 — modelo de ameaça

Crie um modelo para uma clínica que armazena agendamentos:

- ativos;
- adversários;
- superfícies;
- impactos;
- controles;
- riscos residuais.

Não use dados reais. A resposta deve considerar phishing, erro interno, backup, fornecedor e acesso indevido.

### Exercício 3 — matriz de fontes

Escolha três documentos públicos sobre um caso histórico:

- um documento oficial;
- um artigo acadêmico;
- uma reportagem.

Para cada um, registre:

- qual fato ele sustenta;
- qual ponto de vista apresenta;
- o que não pode ser concluído;
- se a data é atualizada;
- se existe risco de copiar conteúdo protegido.

### Exercício 4 — revisão editorial

Pegue um parágrafo hipotético com nomes, horários, localização e detalhes técnicos desnecessários. Produza:

1. versão original;
2. versão minimizada;
3. justificativa das remoções;
4. registro do que precisa continuar preservado em ambiente autorizado.

### Exercício 5 — análise de caso

Use o cartão de caso com uma fonte pública do repositório:

- escreva uma linha do tempo;
- separe fatos e inferências;
- identifique dois limites da fonte;
- proponha três lições defensivas;
- remova qualquer detalhe operacional desnecessário.

### Exercício 6 — resposta a incidente

Cenário sintético: um colaborador publica por engano um documento com metadados pessoais.

Descreva:

1. contenção;
2. preservação do registro do incidente;
3. remoção ou substituição do arquivo;
4. comunicação aos afetados;
5. revisão de permissões;
6. melhoria do processo;
7. critério para decidir o que pode ser publicado depois.

---

## 13. Perguntas frequentes

### Tor é ilegal?

Uma tecnologia não deve ser classificada apenas pelo uso criminoso de algumas pessoas. Tor tem usos legítimos de privacidade, pesquisa, jornalismo e resistência à censura. A legalidade depende da atividade, da jurisdição e do contexto.

### VPN torna alguém anônimo?

Não. VPN pode proteger uma parte da conexão ou permitir acesso remoto, mas desloca confiança para um provedor ou organização e não elimina riscos de endpoint, conta, metadados e comportamento.

### Criptografia esconde toda a comunicação?

Não necessariamente. Criptografia pode proteger conteúdo, mas metadados, endpoints, horários, destinatários ou dispositivos podem continuar expostos.

### Um pseudônimo é suficiente para proteger identidade?

Não. Pseudônimos podem ser correlacionados com hábitos, linguagem, contas, documentos, relações e outros sinais.

### O repositório fornece um tutorial de OPSEC?

Não. A seção de OPSEC é defensiva: trata de autorização, minimização, proteção de dados, cadeia de custódia e resposta a incidentes. Não fornece um manual de evasão.

### Posso adicionar um novo caso?

Sim, se ele for público, encerrado ou suficientemente documentado, tiver fonte verificável e puder ser descrito sem links ativos, dados pessoais ou instruções operacionais. Consulte [CONTRIBUTING.md](../CONTRIBUTING.md).

### Posso publicar uma denúncia sobre alguém?

Não use o repositório para investigar, expor ou acusar pessoas. O projeto analisa casos documentados e fontes públicas com cuidado processual. Relatos de conteúdo inseguro devem evitar repetir material sensível.

### Como corrigir uma informação?

Abra uma issue de [correção factual](https://github.com/VIDORETTO/darkweb-anonimato-educacional/issues/new?template=correcao-factual.md) com localização, correção sugerida e fonte.

---

## 14. Roteiro de estudo

### Nível 1 — conceitos

- diferença entre deep web e dark web;
- privacidade, confidencialidade, integridade e autenticidade;
- pseudonimidade e rastreabilidade;
- modelo de ameaça básico.

**Resultado esperado:** explicar por que “anonimato” é relativo.

### Nível 2 — tecnologia

- Tor e onion services;
- VPNs;
- criptografia;
- metadados;
- endpoints e infraestrutura;
- propriedades de criptoativos.

**Resultado esperado:** explicar o que cada tecnologia protege e não protege.

### Nível 3 — análise histórica

- linha do tempo;
- fonte primária;
- status processual;
- fatos versus inferências;
- cooperação internacional;
- governança e centralização.

**Resultado esperado:** analisar um caso sem sensacionalismo e sem instruções operacionais.

### Nível 4 — pesquisa aplicada

- matriz de afirmações;
- cadeia de custódia;
- minimização;
- revisão editorial;
- exercício com dados sintéticos;
- resposta a incidente.

**Resultado esperado:** produzir uma análise defensiva verificável e segura.

### Nível 5 — contribuição

- revisar documentação;
- adicionar fontes;
- identificar incertezas;
- melhorar acessibilidade;
- corrigir dados;
- manter limites de segurança.

**Resultado esperado:** contribuir sem ampliar risco para leitores ou terceiros.

---

## 15. Checklist geral

### Antes de pesquisar

- [ ] O objetivo é legítimo e está autorizado.
- [ ] O modelo de ameaça está documentado.
- [ ] Os dados são públicos, sintéticos ou consentidos.
- [ ] Existe limite de coleta e retenção.
- [ ] Há plano para material sensível inesperado.

### Durante a análise

- [ ] A fonte, data e contexto foram registrados.
- [ ] Fato, alegação, decisão e inferência estão separados.
- [ ] O original foi preservado quando necessário.
- [ ] Dados pessoais desnecessários não foram replicados.
- [ ] Nenhum sistema de terceiro foi acessado sem autorização.

### Antes de publicar

- [ ] Os links são verificáveis e apropriados.
- [ ] O documento não contém credenciais ou endereços operacionais.
- [ ] Os metadados foram revisados.
- [ ] O texto não ensina evasão, invasão ou fraude.
- [ ] A linguagem não glorifica crime ou expõe vítimas.
- [ ] As limitações estão declaradas.
- [ ] Outra pessoa revisou conteúdo sensível.

### Ao contribuir com este repositório

- [ ] Li o [aviso legal e ético](../DISCLAIMER.md).
- [ ] Li [CONTRIBUTING.md](../CONTRIBUTING.md).
- [ ] Incluí uma fonte adequada.
- [ ] Atualizei índice, dados ou referências quando necessário.
- [ ] Mantive a licença e a atribuição.
- [ ] Não copiei trechos extensos de obras protegidas.

---

## 16. Referências e aprofundamento

### Fontes oficiais

- [DOJ — Ross Ulbricht sentenciado](https://www.justice.gov/usao-sdny/pr/ross-ulbricht-aka-dread-pirate-roberts-sentenced-manhattan-federal-court-life-prison)
- [DOJ — AlphaBay encerrado](https://www.justice.gov/archives/opa/pr/alphabay-largest-online-dark-market-shut-down)
- [Europol — operação coordenada contra mercados dark web](https://www.europol.europa.eu/media-press/newsroom/news/massive-blow-criminal-dark-web-activities-after-globally-coordinated-operation)
- [DOJ — acusações relacionadas ao Wall Street Market](https://www.justice.gov/archives/opa/pr/three-germans-who-allegedly-operated-dark-web-marketplace-over-1-million-users-face-us)
- [Tor Project — Onion Services](https://community.torproject.org/onion-services/)
- [Tor Project](https://www.torproject.org/)
- [NIST — Privacy Framework](https://www.nist.gov/privacy-framework)
- [ANPD — Autoridade Nacional de Proteção de Dados](https://www.gov.br/anpd/pt-br)
- [LGPD — texto legal atualizado](https://www.planalto.gov.br/ccivil_03/_ato2015-2018/2018/lei/l13709.htm)

### Literatura acadêmica

- Christin, N. (2013). [Traveling the Silk Road: A Measurement Analysis of a Large Anonymous Online Marketplace](https://doi.org/10.1145/2488388.2488408).
- Soska, K.; Christin, N. (2015). [Measuring the Longitudinal Evolution of the Online Anonymous Marketplace Ecosystem](https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/soska).
- Van Buskirk, J. et al. (2016). [Who sells what? Country specific differences in substances available for purchase on the Internet](https://doi.org/10.1016/j.drugpo.2015.11.022).

A lista curada e as observações metodológicas estão em [07 — Referências e fontes](07-referencias.md).

---

## 17. Limitações e atualização

Este guia não é uma enciclopédia completa. Ele tem limitações:

- fontes oficiais podem refletir apenas a perspectiva de uma investigação;
- páginas podem ser alteradas ou arquivadas;
- leis e políticas mudam;
- casos diferentes não são perfeitamente comparáveis;
- ausência de um detalhe em uma fonte não prova que ele nunca existiu;
- conclusões sobre atribuição exigem contexto e grau de confiança;
- tecnologia, por si só, não explica todo resultado histórico.

Ao atualizar o documento:

1. registre a fonte e a data;
2. explique o que mudou;
3. mantenha fatos e inferências separados;
4. revise o risco de uso indevido;
5. atualize os capítulos relacionados;
6. acrescente uma entrada no [CHANGELOG.md](../CHANGELOG.md) quando a mudança for relevante.

A versão atual foi escrita para servir como mapa geral do repositório. Para detalhes específicos, siga os documentos separados e suas referências.

---

## Apêndice A — Glossário rápido

- **Deep web:** conteúdo não indexado normalmente por mecanismos de busca.
- **Dark web:** serviços em redes ou camadas que exigem software ou configuração específica.
- **Onion service:** serviço publicado na rede Tor.
- **Pseudonimidade:** uso de identificador diferente do nome civil.
- **Anonimato:** impossibilidade de associar uma ação a uma identidade dentro de um modelo de ameaça definido.
- **Metadado:** informação sobre um arquivo, comunicação ou evento.
- **OPSEC:** processo de proteger informação e reduzir exposição operacional em contexto autorizado.
- **OSINT:** coleta e análise responsável de informação pública.
- **Atribuição:** associação de atividade ou evidência a uma entidade com confiança explicitada.
- **Cadeia de custódia:** registro de coleta, acesso, transferência e preservação de evidência.

Consulte o [Glossário completo](glossario.md) para mais termos.

## Apêndice B — Regra final

> Se uma explicação puder ensinar uma pessoa a proteger sistemas legítimos sem ensinar outra a esconder um crime, ela pertence ao escopo deste projeto. Se o detalhe aumentar risco, exponha pessoas ou virar um roteiro operacional, substitua-o por uma explicação mais geral.
