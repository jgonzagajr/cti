# Cyber Threat Intelligence (CTI) & MISP — Referências

Repositório de links, documentação técnica, comunidade e recursos práticos compartilhados na palestra sobre **Operacionalização de Cyber Threat Intelligence com MISP**, apresentada no **2º Encontro de Tecnologia dos Produtos Digitais da Justiça do Trabalho (15 anos do PJe)** no Tribunal Superior do Trabalho (TST).

---

## 1. Ecossistema MISP (Documentação, Base e Comunidade)

* **Portal Oficial:** [misp-project.org](https://www.misp-project.org/)
* **Documentação Oficial (MISP Book):** [circl.lu/doc/misp](https://www.circl.lu/doc/misp/)
* **Código-fonte (Core):** [github.com/MISP/MISP](https://github.com/MISP/MISP)
* **Taxonomias (Classificação e Tags):** [misp-project.org/taxonomies.html](https://www.misp-project.org/taxonomies.html)
* **Warninglists (Prevenção de Falsos Positivos):** [misp-project.org/warninglists.html](https://www.misp-project.org/warninglists.html)
* **MISP Galaxies (Clusters de Atores, Ferramentas e MITRE):** [github.com/MISP/misp-galaxy](https://github.com/MISP/misp-galaxy)
* **Treinamentos Abertos (CIRCL):** [misp-project.org/training](https://www.misp-project.org/training/)
* **Comunidade Global (Zulip):** [misp-project.org/community](https://www.misp-project.org/community/)
* **Lista de Discussão MISP-BR (CERT.br):** [cert.br/misp](https://cert.br/misp/)

---

## 2. Automação, Extensões e Deploy

* **PyMISP (Biblioteca Python para API e Automação):** [github.com/MISP/PyMISP](https://github.com/MISP/PyMISP)
* **MISP Modules (Enriquecimento, Importação e Exportação):** [github.com/MISP/misp-modules](https://github.com/MISP/misp-modules)
* **Deploy com Docker (`misp-docker` oficial):** [github.com/MISP/misp-docker](https://github.com/MISP/misp-docker)
* **Deploy em Kubernetes:** suporte via containers oficiais do `misp-docker` e manifestos/Helm charts mantidos pela comunidade para ambientes orquestrados.

---

## 3. Padrões, Frameworks e Maturidade em CTI

* **MITRE ATT&CK:** [attack.mitre.org](https://attack.mitre.org/) — Base de conhecimento de táticas, técnicas e procedimentos (TTPs).
* **TLP 2.0 (Traffic Light Protocol):** [first.org/tlp](https://www.first.org/tlp/) — Padrão de classificação para compartilhamento seguro de informações.
* **PAP (Permissible Actions Protocol):** [first.org/pap](https://www.first.org/pap/) — Define as ações permitidas ao receptor sobre a inteligência compartilhada.
* **STIX / TAXII (OASIS):** [oasis-open.github.io/cti-documentation](https://oasis-open.github.io/cti-documentation/) — Padrões abertos para representação e transporte estruturado de CTI.
* **CTI-CMM (Capability Maturity Model):** [cti-cmm.org](https://cti-cmm.org/) — Modelo para avaliação e evolução de maturidade em CTI.

---

## 4. Ecossistema Brasileiro e Setor Público

* **CERT.br (NIC.br):** [cert.br](https://cert.br/) — Centro de Estudos, Resposta e Tratamento de Incidentes de Segurança no Brasil.
* **CTIR Gov:** [gov.br/ctir](https://www.gov.br/ctir/pt-br) — Centro de Prevenção, Tratamento e Resposta a Incidentes Cibernéticos de Governo.
* **CNJ – Resolução nº 396/2021:** [atos.cnj.jus.br](https://atos.cnj.jus.br/atos/detalhar/3974) — Estratégia Nacional de Segurança Cibernética do Poder Judiciário (ENSEC-PJ).

---

## 5. Feeds Abertos, Enriquecimento e Priorização

* **CISA KEV (Known Exploited Vulnerabilities):** [cisa.gov/known-exploited-vulnerabilities-catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog) — Catálogo de vulnerabilidades comprovadamente exploradas.
* **FIRST EPSS (Exploit Prediction Scoring System):** [first.org/epss](https://www.first.org/epss/) — Probabilidade estatística de exploração de CVEs nos próximos 30 dias.
* **Abuse.ch (URLhaus, MalwareBazaar, ThreatFox, Feodo Tracker):** [abuse.ch](https://abuse.ch/) — Feeds de alta fidelidade com integração nativa no MISP.
* **Shadowserver Foundation:** [shadowserver.org](https://www.shadowserver.org/) — Relatórios diários gratuitos de exposição e comprometimento para redes institucionais (ASN/CIDR).
* **AlienVault OTX:** [otx.alienvault.com](https://otx.alienvault.com/) — Comunidade aberta de compartilhamento de pulsos e IoCs.
* **OpenCTI:** [github.com/OpenCTI-Platform/opencti](https://github.com/OpenCTI-Platform/opencti) — Plataforma open-source complementar para gestão de conhecimento e grafos de ameaças (integra-se nativamente ao MISP).

---

## Contato

**Josival Gonzaga Jr.**  
Analista Judiciário (TI) — Divisão de Segurança Cibernética (DSC/SETIC) — TRT5  
* **GitHub:** [github.com/jgonzagajr](https://github.com/jgonzagajr)
* **LinkedIn:** [linkedin.com/in/jgonzagajr](https://www.linkedin.com/in/jgonzagajr)
