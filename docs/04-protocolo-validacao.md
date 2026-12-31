# Protocolo de validação proposto (HEMO-VALIDATION)

> Protocolo para avaliação por laboratório qualificado. Não executar com sangue
> humano fora de instituição aprovada, com comitê de ética e biossegurança.
> Cada fase tem portão de decisão: **não passar = parar ou redesenhar**.

## Fase 0 — Revisão e desenho (sem bancada)
- Revisão sistemática curta: adsorventes de aldeídos, MIP anti-4-HNE, fração
  livre vs. ligada do 4-HNE em plasma.
- Definir método analítico (LC-MS/MS para 4-HNE livre; ensaio de adutos à parte).
- Pré-registrar hipóteses, controles e critérios de parada.
- **Portão:** se a fração livre acessível for desprezível frente à ligada,
  repensar alvo antes de gastar com material.

## Fase 1 — Material em meio simples
- Síntese/caracterização do candidato (MIP) e do controle NIP: morfologia,
  área superficial, porosidade, grupos funcionais, estabilidade.
- Isotermas e cinética de adsorção de 4-HNE em tampão; seletividade frente a
  MDA, acroleína, 4-HHE, hexanal, glicose, ureia.
- Balanço de massa completo (quanto entrou, quanto ficou, quanto saiu).
- **Portão:** seletividade MIP > NIP de forma reprodutível; senão, parar.

## Fase 2 — Matriz biológica complexa (plasma)
- Plasma humano de banco/instituição aprovada, com ética e consentimento para
  pesquisa; 4-HNE endógeno e/ou adicionado em concentração declarada.
- Medir: 4-HNE livre antes/depois, albumina, proteínas totais,
  imunoglobulinas, fibrinogênio, medicamentos-modelo (ex.: um fármaco ligado a
  albumina) para detectar remoção indevida.
- Fouling: desempenho após exposição repetida ao plasma.
- **Portão:** captura seletiva mantida em plasma sem perda relevante de
  proteínas; senão, parar ou trocar estratégia de material.

## Fase 3 — Sangue total em circuito de bancada
- Circuito extracorpóreo fechado de bancada (ver arquitetura), sangue total
  anticoagulado de fonte aprovada; controles em paralelo.
- Hemocompatibilidade (espírito ISO 10993-4): hemólise (hemoglobina livre),
  contagem/ativação plaquetária, leucócitos, complemento (C3a/C5a/SC5b-9),
  coagulação (TAT, D-dímero), citocinas.
- Partículas e lixiviáveis no efluente; integridade do cartucho.
- **Portão:** perfil comparável ao circuito controle; qualquer sinal forte de
  hemólise/coagulação/complemento = parar e redesenhar superfície/material.

## Fase 4 — Segurança do material (pré-clínico inicial)
- Citotoxicidade, sensibilização, irritação, toxicidade de extratos
  (família ISO 10993), endotoxina, esterilização e efeito dela no material,
  estabilidade de prateleira.
- **Portão:** sem aprovação nesta fase, nenhum estudo animal se justifica.

## Fase 5 — Pré-clínico animal (somente se Fases 1–4 passarem)
- Modelo animal aprovado por CEUA, desfechos de segurança primeiro
  (hemodinâmica, hematologia, bioquímica, histologia), eficácia depois.
- **Portão:** segurança demonstrada e justificativa clínica plausível.

## Fase 6 — Clínico (somente com ANVISA + CEP/CONEP)
- Investigação clínica de dispositivo médico conforme regulação brasileira,
  fases progressivas, desfechos clínicos reais — não só biomarcador.
- **Portão:** benefício clínico demonstrado; biomarcador sozinho não basta.

## Regras transversais
- Nenhuma fase pula a anterior. Resultado negativo é resultado: publicar.
- Dados brutos e métodos abertos neste repositório quando existirem.
- Conflitos de interesse declarados. Nenhuma alegação pública além da evidência.
