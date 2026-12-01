# Systems Analysis and Modeling: SuperShop

Project for the **Systems Analysis and Modeling (AMS)** course at Instituto Superior Técnico, 2023/2024.

Modelling of **SuperShop**, a fictional retail chain, from several perspectives: its enterprise architecture, its business processes, the life cycle of its suppliers and the structure of a device used in its stores. Each view uses the modelling language that fits it: **ArchiMate**, **BPMN**, **UML** and **SysML**.

## Course Objectives

- Understand the main aspects of requirements engineering and how it applies to real projects
- Design and specify information systems with modelling languages such as ArchiMate, BPMN, UML and SysML, mainly from the perspectives of enterprise architecture, business processes and information systems analysis
- Write requirements specifications that combine text with visual models
- Validate requirements to ensure their quality
- Use modelling and requirements engineering tools

## Enterprise Architecture (ArchiMate)

Made with **Archi**.

**A1, Business context:** the actors and roles involved with SuperShop, such as suppliers, producers, distributors, the organisational units and their staff.

<p align="center">
  <img src="E1/A1.png" alt="ArchiMate business context" width="600">
</p>

**A2, Business overview (layered view):** the business processes and services, and the applications that support them, including the supply chain management system (SCM) and its modules, linked to the units that use them.

<p align="center">
  <img src="E1/A2.png" alt="ArchiMate layered view" width="850">
</p>

## Business Processes (BPMN)

Made with **Camunda Modeler**.

**P1, Supplier management:** how the supplier management unit handles suppliers, from a spontaneous application or an invitation, through a quick and then a detailed review, to the supplier becoming active, suspended or cancelled. It includes response deadlines and uses the SCM as a data store.

<p align="center">
  <img src="E1/P1.png" alt="BPMN supplier management process" width="750">
</p>

**P2, Managing items in the stores:** a collaboration between the units involved, from the daily suggestions of items to order, through ordering and collection routes, to receiving deliveries and putting items on the shelves or in the warehouse.

<p align="center">
  <img src="E1/P2.png" alt="BPMN item management process" width="750">
</p>

## Supplier Life Cycle (UML)

A **state machine** for a supplier: candidate, invited, active, suspended, cancelled or without response, with the events that move it between states (an application being reviewed, an invitation being answered, a 72-hour deadline passing, a decision by the coordinator, an order not delivered). Made with **Enterprise Architect** (`uml3.qea`).

## Store Device (SysML)

The structure of the **SCM handheld device** (PDA) used by store staff: a **block definition diagram** of its parts (touchscreen, barcode reader, RFID reader, printer and its paper, ink and RFID-tag reservoirs) and an **internal block diagram** of how they connect, including Wi-Fi communication. Made with **Enterprise Architect** (`SysML3.qea`).

## Repository Structure

```
E1/
├── 99_E1_RELATÓRIO.pdf   # Report with the four diagrams (Portuguese)
├── A1, A2 (.archimate, .png)   # ArchiMate models
├── P1, P2 (.bpmn, .png)        # BPMN models
└── 99_E1_DADOS.zip       # Submitted model files
uml3.qea      # UML state machine (Enterprise Architect)
SysML3.qea    # SysML block diagrams (Enterprise Architect)
```

## Authors

Group 99
- João Fidalgo
- Francisco Gouveia
- Tomás Cruz
