---
publish: true
related:
  - "[[Obiettivi]]"
  - "[[Strumenti]]"
  - "[[Chi sono]]"
---
```mermaid
%%{init: {"flowchart": {"nodeSpacing": 70, "rankSpacing": 90}}}%%
flowchart TB
    P["Ecco cosa troverai qua"]
    O["Obiettivi"]
    S["Strumenti"]
    C["Chi sono"]
    P --> O
    P --> S
    P --> C
    O ~~~ S ~~~ C
    click O "./obiettivi"
    click S "./strumenti"
    click C "./chi-sono"
```
