<p align="center">
  <img src="assets/Logo.png?v=2" alt="HARPIA" width="380">
</p>
<p align="center">
  <strong>Plataforma Inteligente de Monitoramento e Análise Técnica Aeronáutica</strong><br>
  <a href="https://github.com/ASC35">Andressa da Silva Covo</a> · Análise e Desenvolvimento de Sistemas · Fatec Campinas<br>
  <a href="#english">Read in English</a>
</p>

Projetei o **HARPIA** para detectar anomalias em voo e acompanhar como elas evoluem ao longo da vida de uma aeronave. A plataforma reunirá dados de bordo e registros de manutenção em uma linha do tempo. Assim, equipes técnicas poderão localizar o primeiro indício de um problema e conferir as evidências por trás de cada alerta.

Na simulação de um **Airbus A320-214**, um agente de inteligência artificial analisará os dados a bordo mesmo sem conexão. Em solo, outro agente consultará o histórico para identificar padrões, como uma anomalia que volta a ocorrer após a troca de um componente.

> **Projeto de graduação em desenvolvimento**  
> Concluí a especificação dos requisitos e o desenho da arquitetura. O banco de dados passou pelos primeiros testes em laboratório. A próxima etapa é implementar os serviços em **Python** com **FastAPI**.

## Minha contribuição

| Área | Trabalho realizado |
| --- | --- |
| Requisitos | Especifiquei os casos de uso e vinculei as regras de negócio aos critérios de aceitação e aos testes planejados. |
| Arquitetura | Projetei **5 microsserviços** e defini **6 contratos de integração**, incluindo a comunicação entre a aeronave e o servidor. |
| Banco de dados | Modelei voos, componentes, intervenções e alertas em **21 tabelas no PostgreSQL**, com 32 chaves estrangeiras. |

## Tecnologias selecionadas

- **Backend** · `Python` `FastAPI` `Pydantic`
- **Histórico e fila de bordo** · `PostgreSQL` `SQLite`
- **Testes automatizados** · `pytest` `HTTPX`
- **Interface** · `React` `TypeScript` `Vite`

## Duas decisões de engenharia

### Preservar o histórico de um alerta

Para impedir que um alerta seja encerrado sem análise, defini uma sequência obrigatória de estados. Cada mudança exige a identificação do responsável, o horário e uma justificativa.

**Novo → Reconhecido → Em análise → Encerrado**

A regra foi testada em duas bases PostgreSQL. Ambas rejeitaram a tentativa de passar um alerta diretamente de **Novo** para **Encerrado**.

### Evitar alertas duplicados quando a conexão cai

Se o servidor gravar um alerta e a confirmação se perder, o sistema de bordo deverá reenviar a mesma mensagem. A solução que projetei preserva o identificador original para que o servidor reconheça o reenvio e devolva o recibo já emitido.

Esse será o primeiro teste de integração de ponta a ponta. O histórico deverá mostrar **duas tentativas de envio e um único alerta**.

## Avaliação experimental

O estudo investigará a influência do histórico técnico de uma aeronave na capacidade da inteligência artificial de identificar anomalias e reconhecer padrões de recorrência.

A avaliação utilizará cenários simulados e condições controladas de acesso ao histórico de voos e aos registros operacionais e de manutenção.

Entre os indicadores avaliados estarão a precisão das detecções, a sensibilidade, o tempo de identificação das anomalias e a ocorrência de falsos alertas.

*Conclusão prevista para maio de 2027. O estudo usa uma aeronave fictícia e dados simulados em ambiente de pesquisa.*

---

## English

**HARPIA · Intelligent Aircraft Monitoring and Technical Analysis Platform**

I designed **HARPIA** to detect in-flight anomalies and track how they evolve over an aircraft’s lifetime. By bringing flight data and maintenance records together in one timeline, the platform will help technical teams pinpoint the first sign of a problem and trace each alert back to the evidence behind it.

In a simulated **Airbus A320-214**, an onboard AI agent will analyze flight data even when the aircraft is offline. A ground-based agent will compare those signals with the aircraft’s history to identify recurring issues, including those that return after a component replacement.

> **Undergraduate project in development**  
> Requirements and architecture are complete. The database has been tested in a lab. My next step is to implement the services in **Python** with **FastAPI**.

### My contribution

| Area | Work completed |
| --- | --- |
| Requirements | Specified use cases and mapped business rules to acceptance criteria and planned tests. |
| Architecture | Designed **5 microservices** and defined **6 integration contracts**, including aircraft-to-ground communication. |
| Database | Modeled flights, components, maintenance actions and alerts in **21 PostgreSQL tables** with 32 foreign keys. |

### Selected technologies

- **Backend** · `Python` `FastAPI` `Pydantic`
- **Historical records and onboard queue** · `PostgreSQL` `SQLite`
- **Automated testing** · `pytest` `HTTPX`
- **Frontend** · `React` `TypeScript` `Vite`

### Two engineering decisions

#### Preserving the history of an alert

I defined a sequence of states to ensure that each alert is reviewed before closure. Every transition requires a user identity, a timestamp and a reason.

**New → Acknowledged → Under review → Closed**

The rule was tested on two local PostgreSQL databases. Both rejected an attempt to move an alert directly from **New** to **Closed**.

#### Preventing duplicate alerts after a connection loss

If the server saves an alert but the acknowledgment is lost, the onboard system must resend the same message. My design preserves the original message identifier so the server can recognize the retry and return the original receipt.

This will be the first end-to-end integration test. The expected outcome is **two recorded attempts and one alert** in the aircraft’s history.

### Experimental evaluation

The study will investigate how an aircraft's technical history influences the ability of artificial intelligence to detect anomalies and recognize recurring patterns.

The evaluation will use simulated scenarios with controlled access to flight history, operational records and maintenance documentation.

Performance metrics will include detection precision, recall, detection latency and false alert rates.

*Expected completion in May 2027. The study uses a fictional aircraft and simulated data in a research environment.*
