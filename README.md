# Reconhecimento Passivo (OSINT) de uma Organização

Projeto final do **Curso de Cibersegurança da Master.D** (outubro de 2026).

O objetivo foi caracterizar o "adversário", ou seja, perceber o que um atacante consegue saber sobre uma organização **sem enviar um único pacote para os seus sistemas**. O alvo foi o domínio da própria escola, no âmbito de um exercício académico autorizado.

> ⚠️ **Nota ética:** Este repositório é um resumo da metodologia e das conclusões. O relatório completo não é publicado porque contém nomes de pessoas, endereços e detalhes de infraestrutura de uma organização real. Toda a informação foi recolhida de fontes públicas, sem scanning, sem tentativas de acesso e sem contacto com a organização.

## Âmbito e regras

- Reconhecimento **estritamente passivo**: proibida qualquer interação direta com sistemas, redes, processos ou pessoal.
- Ferramentas permitidas pelo enunciado: Netcraft Site Report, Censys, MaxMind GeoIP Demo, Google e Maltego (Transforms gratuitos).
- Fonte complementar: registos societários públicos (atos publicados e agregadores de informação empresarial).

## Metodologia

O trabalho foi feito em cinco fases, cada uma com uma pergunta:

| Fase | Ferramenta | Pergunta |
|---|---|---|
| 1 | **Netcraft Site Report** | Quem aloja o domínio, em que bloco de IPs, com que DNS, servidor web e TLS? |
| 2 | **Censys** | Que portas, serviços e certificados existem? Que histórico de certificados e relações DNS? |
| 3 | **MaxMind GeoIP** | Onde estão fisicamente os IPs encontrados? |
| 4 | **Maltego + Google** | Como se ligam domínio → DNS → IP → email? Que pessoas e documentos estão indexados? |
| 5 | **Registos públicos** | Que informação societária e financeira está disponível? |

O relatório responde a cinco pontos: domínios, subdomínios, IPs e localização; serviços e sistemas operativos; emails e utilizadores; administradores de sistemas; informação sensível exposta.

## Principais conclusões

- **Superfície técnica pequena e bem gerida.** Alojamento em cloud com balanceadores de carga, certificados renovados automaticamente, DNSSEC ativo, TLS 1.2 com PFS e banners sem versões de software.
- **Mas a superfície é heterogénea fora do site principal.** A enumeração alargada de subdomínios revelou painéis de alojamento, interfaces de webmail públicas, páginas de autenticação e um ambiente de *staging* visíveis na internet.
- **O histórico de certificados é uma fonte poderosa.** Certificados antigos com vários nomes (SAN) revelaram domínios e empresas relacionadas que partilharam infraestrutura.
- **O maior risco está nas pessoas e na organização.** Nomes e funções de IT em redes profissionais, um padrão previsível de emails e o fornecedor de correio identificado chegam para montar uma campanha de phishing credível.
- **A informação torna-se perigosa quando é encadeada.** Nenhum dado isolado é secreto, mas juntos permitem construir um pretexto de engenharia social.

### Síntese de risco

| Área | Nível de risco |
|---|---|
| Domínios / IPs | Médio |
| Serviços / SO | Médio-Alto |
| Emails | Médio |
| Administradores | Médio-Alto |
| Informação sensível | Baixo |

## Recomendações (gerais)

1. Rever a informação sobre funções técnicas publicada em redes profissionais.
2. Evitar certificados SAN que juntem domínios de entidades diferentes.
3. Não publicar subdomínios internos em DNS público.
4. Reforçar a política SPF (`~all` → `-all`) e restringir os blocos autorizados.
5. Limitar o acesso público a interfaces de webmail e ambientes de staging.
6. Inventariar e desativar subdomínios antigos.
7. Monitorizar periodicamente o que está indexado sobre a organização.

## Limitações

- Os dados refletem o momento em que foram indexados, não necessariamente o estado atual.
- Serviços e sistemas operativos são deduzidos a partir das respostas dos servidores, sem verificação direta.
- A geolocalização indica o centro de dados do fornecedor, não a localização da empresa.

## O que aprendi

Um reconhecimento só com fontes públicas permite reconstituir com bastante detalhe a arquitetura, os fornecedores, as relações empresariais e as pessoas responsáveis pelos sistemas de uma organização. Do lado defensivo, isto mostra que monitorizar a própria exposição em OSINT faz parte da segurança.
