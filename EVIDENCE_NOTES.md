# Evidence index and publication checks

All included images were supplied by the lab owner during the project conversation and were copied without visual modification.

| File | What it shows | Limitation |
| --- | --- | --- |
| `01-workstation-ou.webp` | Root-level `NEXUM - Workstations` OU exists | Does not, by itself, prove effective policy |
| `02-security-policy-900-seconds.webp` | GPMC setting `Machine inactivity limit = 900 seconds` | Does not prove delivery |
| `03-gpresult-applied-gpo.webp` | `CLIENT-01` and applied custom GPO | Does not alone show effective timeout value |
| `04-windows-lock-screen.webp` | Password required for `itlab01` on CLIENT-01 | Does not independently show elapsed inactivity or rule out other causes |

## Outstanding items
- A screenshot of the registry query was reported captured but was not uploaded into this project package. Add it locally as `evidence/05-registry-query.webp` or PNG if desired, and amend the README's evidence note.
- An independently measured lock time was not recorded.
- Rollback was documented but not performed.

## Publish-safely checklist
- Ensure no passwords, private keys, tokens, recovery codes, or employer-confidential data appear.
- The account and domain shown are fictional lab identities; identify the project as **simulated enterprise/home lab**.
- Explain what screenshots prove and what they do not.
- Avoid saying the configuration was deployed to a real company or hundreds of devices.
