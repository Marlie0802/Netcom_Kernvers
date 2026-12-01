# Kernvers PoC - Netcom Solutions (Bedrijvenproject 2404)

Ontwerp voor een Proof of Concept van het technisch ontwerp voor Kernvers Groep B.V.: aantoonbare scheiding van IT, OT, winkels en gasten, met gecontroleerde gegevensuitwisseling. Interne voortgang staat in `STATUS.md`. Het klantdocument v0.5 staat in `oplevering/`; de technische uitwerking en bouwdocumentatie staan in `docs/`, `inventory/` en `tests/`.

## Technische bijlagen en interne werkdocumenten

| # | Product | Bestand |
|---|---|---|
| 1 | Samenvatting project en requirements | `docs/01-projectsamenvatting.md` |
| 2 | Ontbrekende informatie / open vragen | `docs/02-ontbrekende-informatie.md` |
| 3 | Tegenstrijdigheden | `docs/03-tegenstrijdigheden.md` |
| 4 | Hardware-inventarisatie (+ script) | `docs/04-hardware-inventarisatie.md`, `scripts/hw-inventory/collect_hw.sh` |
| 5 | Productkeuzeregister (PO-keuzes 27-11 verwerkt) | `docs/decisions/05-beslisregister.md` |
| 6 | Voorgestelde PoC-scope | `docs/06-poc-scope.md` |
| 7 | Fysieke en logische netwerktekening | `diagrams/poc-logisch.pdf`, `diagrams/poc-fysiek.pdf`, `docs/architecture/07-netwerktekening.md` |
| 8 | Gevalideerd VLAN- en IP-plan incl. server-IP's | `docs/architecture/08-vlan-ip-plan.md` (gegenereerd), `inventory/` |
| 9 | Proxmox- en Ceph-ontwerp | `docs/architecture/09-proxmox-ceph-ontwerp.md` |
| 10 | VM- en containerplanning | `docs/architecture/10-vm-planning.md` (gegenereerd) |
| 11 | PoC-firewallmatrix | `infrastructure/firewall/poc-firewallmatrix.csv`, `docs/architecture/11-firewallmatrix.md` |
| 12 | Requirement- en acceptatietestmatrix | `docs/requirements/requirement-testmatrix.csv`, `docs/requirements/12-...md`, `tests/poc-testplan.md` |
| 13 | Bouwplanning | `docs/13-bouwplanning.md` |
| 14 | Afwijkingen t.o.v. TO | `docs/deviations/14-afwijkingen-to.md` |
| 15 | Risicoanalyse en rollback | `docs/15-risico-rollback.md` |

Alles samen in één werkboek: `Kernvers-PoC-werkboek.xlsx` (IP-plan, adressen, VM's, firewallmatrix, requirements, tests).

## Centrale bron en scripts

`inventory/poc-inventory.yaml` is de enige bron voor VLAN's, subnetten, IP's, VM-ID's en zones. Wijzig nooit een gegenereerd bestand met de hand.

```bash
pip install -r requirements.txt       # benodigd (Python 3.11+)
python3 scripts/validate_inventory.py --check-docs   # controles: dubbele IP's, overlap, VLAN's, gateways, DHCP, capaciteit, docs
python3 scripts/generate_docs.py        # IP-plan, VM-planning, CSV's
python3 scripts/draw_diagrams.py        # tekeningen (SVG + PDF via rsvg-convert)
python3 scripts/build_fw_matrix.py      # PoC-firewallmatrix
python3 scripts/build_req_matrix.py     # requirement-/testmatrix + testplan
python3 scripts/build_workbook.py       # werkboek .xlsx
python3 -m pytest -q tests/             # tests (incl. nagebouwde fouten uit de oude tekening)
```

Of alles in één keer: `make all`.

## Afspraken

- Geen echte bedrijfs-, betaal- of persoonsgegevens; PLC-adressen zijn fictief.
- Geen wachtwoorden in Git (Ansible Vault / `.env` buiten de repository).
- Destructieve acties (schijven wissen, configs vervangen, uitvaltests) alleen na expliciete toestemming (toestemming van docent/beheerder).
- Statussen in de matrix alleen op *Geslaagd* zetten met bewijs in `evidence/`.

## Aanvullingen v0.3

- `docs/architecture/16-capaciteitsscenarios.md`: berekende gebruiksscenario’s.
- `tests/uitvoeringsprotocol.md`: registratie en meetcriteria.
- `docs/17-wijzigingsregister-eindoplevering.md`: voorgestelde wijzigingen aan eerdere documenten.
- `docs/18-begrippenlijst.md`: begrippenlijst.
- `diagrams/poc-overzicht.pdf`: vereenvoudigde architectuur voor de directie.

De volledige productie-Visio-tekening blijft een afzonderlijk actiepunt. De hardware is niet geïnventariseerd en de PoC is niet gebouwd.

## Aanvullingen v0.4

- H: `backup/backupplan.md` (schema, herstel simulaties, Ceph-grenzen).
- I: `docs/architecture/20-applicatiefiches.md`, `21-afhankelijkheden.md`, `applications/afhankelijkheden.csv` en `applications/softwareversies.csv`.
- J: `docs/architecture/22-gegevensstromen.md` en drie gegevensstroomdiagrammen in `diagrams/`, met bewerkbare DOT en SVG.
- K: `docs/architecture/19-intra-vlan-beveiliging.md` en `applications/assetregister/` (SQL-ontwerp en drie query's).
- `tests/prestatie-stabiliteit.md`, `tests/definition-of-done.md`, 41 geplande tests.

Gebruik `pip install -r requirements.txt` voor de Python-generators; voor de nieuwe diagrammen is Graphviz (`dot`) nodig. Softwareversies in het lab worden apart vastgelegd; geen productie-installatie uitgevoerd.

## Begin hier – v0.5
Lees `oplevering/Kernvers-PoC-ontwerp-v0.5.pdf`, `docs/13-bouwplanning.md` en `docs/decisions/23-fortinet-licenties.md`. Drie bouwers, elk 60 uur. `docs/24-nice-to-have.md` is optioneel; de basisinventory is een catalogus met gereserveerde en op-afroep-systemen. De werkelijke Fortinet-variant moet na licentiebevestiging afzonderlijk in de inventory en firewallmatrix worden verwerkt. Alle resultaten zijn nog open. De nieuwe test-ID's POC-42–50 vullen de bestaande matrix aan; gebruik `tests/testformulier-v0.5.md`.
