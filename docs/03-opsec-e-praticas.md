# 03 — OPSEC em contexto defensivo

OPSEC, ou segurança operacional, é um processo de identificar informações sensíveis, adversários, caminhos de exposição e controles. Aqui, o conceito é usado para proteção legítima, pesquisa responsável e análise de incidentes — não como manual para esconder atividade criminosa.

## Modelo de ameaça

Antes de escolher qualquer controle, registre:

- **ativos:** identidade, localização, documentos, credenciais, fontes e dispositivos;
- **adversários:** criminosos, fraudadores, perseguidores, malware ou acesso interno indevido;
- **superfícies:** contas, endpoints, aplicativos, provedores, arquivos, metadados e pessoas;
- **impacto:** fraude, assédio, extorsão, perda financeira, dano físico ou exposição de fonte;
- **controles:** autenticação forte, menor privilégio, atualizações, criptografia e resposta a incidentes;
- **risco residual:** o que permanece possível mesmo depois das medidas.

## Práticas defensivas

### Minimização e compartimentalização

Colete e compartilhe somente o necessário. Separe dados de pesquisa, produção e publicação quando isso reduzir o impacto de um vazamento. Não use identidades falsas para acessar sistemas nem misture pesquisa autorizada com atividade não autorizada.

### Identidade e acesso

Use autenticação multifator, gerenciador de senhas, recuperação segura e revisão periódica de permissões. Uma credencial reutilizada pode transformar um incidente local em comprometimento de várias contas.

### Dispositivos e dados

Mantenha sistemas atualizados, proteja o dispositivo com bloqueio e criptografia, faça backups testados e registre quem pode acessar material sensível. Preserve o original de uma evidência e trabalhe em cópia quando a investigação exigir integridade e cadeia de custódia.

### Metadados e publicação

Antes de publicar um documento legítimo, revise metadados, nomes de arquivo, comentários, histórico de edição e informações incorporadas. Faça isso para proteger pessoas e reduzir exposição acidental, não para ocultar crime ou frustrar investigação válida.

### Pesquisa e OSINT

Use apenas fontes públicas e respeite termos, lei e direitos de terceiros. Não realize varredura, autenticação, engenharia social ou coleta automatizada contra ativos que não estejam autorizados. Registre URL, data de acesso e contexto, mas não replique dados pessoais desnecessários.

## Checklist de revisão

- [ ] O objetivo e a autorização estão documentados.
- [ ] Os ativos e adversários relevantes foram identificados.
- [ ] O acesso usa menor privilégio e autenticação forte.
- [ ] Dados pessoais e metadados desnecessários foram minimizados.
- [ ] Evidências originais, cópias e hashes foram tratados separadamente quando aplicável.
- [ ] Backups e resposta a incidente foram considerados.
- [ ] Incertezas e limitações foram registradas.
- [ ] Nenhum serviço ativo ou sistema de terceiro foi acessado sem autorização.

## O que este capítulo não ensina

Não há aqui instruções para operar mercados, ocultar transações, mascarar autoria, selecionar provedores, burlar controles ou evitar a aplicação da lei. Para conceitos de privacidade, consulte fontes técnicas; para ações concretas, siga políticas institucionais e orientação jurídica qualificada.
