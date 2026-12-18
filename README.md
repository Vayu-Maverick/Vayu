# Vayu

Vayu is Team Vayu's concept for an autonomous, heavy-lift airship designed to deliver cargo to remote locations without relying on runway infrastructure. The project also proposes a smaller airship for ground mapping and survey missions.

**Founder and Lead Engineer:** Kabeer Dave

## Project concept

The heavy-lift proposal combines a buoyant hull, distributed electric propulsion, autonomous flight systems with remote oversight, and winch-lowered cargo pods. A separate smaller-airship concept is intended to support long-endurance mapping and surveying.

A proposed ground tethering system would help keep the heavy-lift airship in place when parked in stronger winds. Mooring loads, anchor requirements, and safe wind and gust limits have not been validated.

```mermaid
flowchart LR
    Lift["Buoyant hull<br/>Hydrogen lift concept<br/>Helium safety envelopes proposed"]
    Power["Solar array +<br/>800 V DC power bus"]
    Propulsion["3 distributed<br/>electric propulsors"]
    Autonomy["Autonomous flight<br/>management"]
    Oversight["Remote operator<br/>oversight"]
    Cargo["Winches lower<br/>ISO cargo pods"]
    Survey["Smaller survey airship"]
    Mapping["Ground mapping<br/>and survey payload"]

    Lift --> Power --> Propulsion
    Autonomy --> Propulsion
    Oversight --> Autonomy
    Lift --> Cargo
    Survey --> Mapping
```

## Proposed design targets

These are early concept-study targets, not tested or certified capabilities:

| Heavy-lift airship | Proposal target |
| --- | ---: |
| Hull length | 240 m |
| Maximum diameter | 48 m |
| Maximum payload | 300 t |
| Range | 12,000 km |
| Cruise speed | 80 km/h |
| Total lift-gas volume | Approximately 420,000 m³ |
| Winch travel | 50 m |

### Smaller mapping and survey airship

The proposed smaller airship is intended for ground mapping and surveying, with:

- **Endurance:** 4–5 days
- **Coverage:** up to 50 km² in a single flight

These are proposed targets only; the smaller aircraft's configuration and performance have not been validated.

## Concept status

Vayu is an early-stage proposal. Detailed engineering, structural and systems analysis, prototyping, testing, safety assessment, and regulatory engagement remain future work. The figures above describe the concept and should not be read as demonstrated performance.

## Project materials

- [Project website](https://vayu-maverick.github.io/Vayu/)
- [Team Vayu pitch deck](TeamVayu_ATLAS_Pitch%20(2).pdf)

The static website is published from the repository root using the GitHub Actions workflow in `.github/workflows/pages.yml`. To preview it locally, open `index.html` in a browser; no build step or dependencies are required.
