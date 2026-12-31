# Arquitetura conceitual

> Tudo nesta página é desenho conceitual. Nenhum componente foi construído ou
> testado pelo projeto.

## Módulos

### HEMOPUR CORE
Base de conhecimento rastreável: componentes do sangue, biomarcadores, alvos
candidatos, evidências com classificação (estabelecido / em investigação /
hipótese / simulação / validação pendente), decisões e versões do dossiê.

### HEMOPUR PREVENT
Organização longitudinal de parâmetros laboratoriais já existentes
(hematológicos, metabólicos, renais, hepáticos, inflamatórios, oxidativos)
para visualização de tendências. **Não diagnostica, não prescreve, não substitui
médico.** Qualquer uso com dados de pessoas exige LGPD, consentimento e, se
interpretar clinicamente, pode virar dispositivo médico (software) regulado.

### HEMOPUR THERAPY (investigação)
Etapas: identificar alvo → selecionar material → capturar em circuito
extracorpóreo → conter/destinar o capturado → medir o que foi removido **e** o
que foi removido indevidamente → avaliar segurança.

### HHC — Homeostatic Control
Modelo conceitual multidimensional (hematológica, imunológica, metabólica,
celular, vascular/hemostática, funcional). Não é índice clínico validado e não
deve gerar número único para decisão médica.

### HEMO-VALIDATION
Escada independente de validação (ver `04-protocolo-validacao.md`), com poder
de parar o projeto em cada portão.

## Circuito extracorpóreo conceitual (bancada, não paciente)

```
[reservatório de sangue/plasma de bancada]
        │  bomba peristáltica (fluxo controlado)
        ▼
[sensor de pressão] → [cartucho adsorvente HEMO-SORB-4HNE contido]
        │                         │
        │              [amostragem entrada/saída p/ LC-MS/MS,
        │               proteínas, hemólise, plaquetas, complemento]
        ▼
[detector de bolhas] → [pinça de segurança] → [retorno ao reservatório]
```

Regras de desenho inegociáveis:
1. Material adsorvente **sempre imobilizado e contido**; nada é injetado.
2. Filtro de partículas na saída do cartucho; efluente analisado para
   partículas/lixiviáveis.
3. Sensores de pressão e detector de ar com parada automática (em bancada,
   para proteger a amostra e o operador; em qualquer futuro uso clínico,
   seriam requisitos de segurança formais).
4. Controles em paralelo: circuito sem cartucho, cartucho NIP, resina
   comercial — sem controle, não há conclusão.

## Catálogo de alvos candidatos (não confirmados)

4-HNE (modelo inicial), MDA, acroleína, 4-HHE, glutationa oxidada, produtos de
glicação avançada, homocisteína, bilirrubina, amônia, ureia, creatinina,
citocinas. Cada um exigiria justificativa e validação próprias; vários já têm
dispositivos ou terapias estabelecidas e não são alvo realista deste projeto.
Listar não é prometer.
