# 02 — Tecnologias de anonimato

Este capítulo explica modelos e limites. Não é um tutorial de configuração, operação ou evasão.

## 2.1 Redes de anonimato

### Tor

Tor encaminha conexões por uma rede distribuída de relays para reduzir a exposição direta da origem. O modelo melhora a privacidade de tráfego, mas não torna pessoas, dispositivos, contas, conteúdo ou comportamento automaticamente anônimos.

A própria documentação do Tor distingue navegação pela rede e onion services. Um onion service é publicado dentro da rede Tor e pode oferecer propriedades de privacidade e disponibilidade; isso não transforma o serviço em legítimo nem elimina riscos de administração, aplicação, endpoint ou abuso.

### I2P e outras redes

I2P e outras redes sobrepostas adotam modelos diferentes de roteamento, descoberta e hospedagem. Comparações úteis devem considerar ameaça, latência, disponibilidade, governança, adoção e histórico — não apenas a promessa de “anonimato”.

## 2.2 Criptografia e comunicação

Criptografia protege confidencialidade e integridade contra determinados observadores. Ela não resolve:

- comprometimento do dispositivo;
- destinatário malicioso ou infiltrado;
- vazamento de metadados;
- erro de configuração;
- coerção, fraude ou uso indevido de credenciais;
- associação entre comportamento, identidade e infraestrutura.

PGP, Signal e TLS são tecnologias com finalidades e modelos de confiança diferentes. O uso correto depende do contexto e da documentação oficial de cada projeto.

## 2.3 VPNs e camadas de rede

Uma VPN desloca parte da confiança para um provedor e pode ter usos legítimos, como acesso remoto corporativo. Ela não é sinônimo de anonimato e não deve ser tratada como uma camada mágica. A pergunta defensiva é: quem pode observar cada trecho, quais registros existem e qual é o impacto de um comprometimento?

## 2.4 Criptoativos e rastreabilidade

Criptoativos não são sinônimo de anonimato. Em muitos sistemas, transações são registradas publicamente e podem ser correlacionadas com outros dados. Recursos de privacidade têm propriedades técnicas, legais e operacionais próprias; descrevê-los aqui serve para compreender rastreabilidade e riscos, não para orientar ocultação de valores.

## 2.5 Regra de ouro

Toda tecnologia protege um modelo de ameaça específico. Uma análise responsável sempre pergunta:

1. qual ativo precisa ser protegido;
2. contra qual adversário;
3. em qual camada a proteção funciona;
4. quais metadados continuam expostos;
5. quais são os riscos residuais e as obrigações legais.

Consulte a documentação oficial do [Tor Project](https://community.torproject.org/onion-services/) para conceitos técnicos, sem confundir privacidade de rede com imunidade a investigação ou responsabilidade.
