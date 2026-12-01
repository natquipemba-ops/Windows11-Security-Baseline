# NEXUMSYSTEMS | Windows 11 Workstation Security Baseline

**Project type:** Simulated enterprise / personal home lab (not a production deployment)  
**Completed functional test:** December 1, 2026  
**Platform:** Oracle VirtualBox  
**Server:** Windows Server 2022 (`DC-1`)  
**Endpoint:** Windows 11 (`CLIENT-01`)  
**Domain:** `NEXUMSYSTEMS.ORG`  
**Status:** GPO configured, applied, and verified; user observed workstation lock following inactivity. Exact elapsed lock time was **not independently measured**. Rollback **documented, not executed**.

## Business scenario

An organization wants to reduce the risk of unauthorized access to unattended workstations. The IT team needs an auditable way to configure an inactivity lock centrally, instead of manually setting it on each employee PC.

## Objective and scope

Deploy a **15-minute (900-second) machine inactivity limit** to a designated Windows 11 test workstation using Active Directory Group Policy, and verify both policy processing and observed behavior.

- **GPO:** `NEXUM - Workstation Security Baseline - LAB`
- **Linked OU:** `OU=NEXUM - Workstations,DC=NEXUMSYSTEMS,DC=ORG`
- **Test computer:** `CN=CLIENT-01,OU=NEXUM - Workstations,DC=NEXUMSYSTEMS,DC=ORG`
- **Computer policy:** `Interactive logon: Machine inactivity limit` = `900` seconds
- **Policy location:** `Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options`
- **Registry verification:** `HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\InactivityTimeoutSecs` = `0x384` (900 decimal)

The OU was a separate, root-level pilot OU. A different pre-existing OU named `Nexum Computers > Workstations` was **not** used. The domain controllers and file server were intentionally outside this test scope.

## Lab topology

```text
NEXUMSYSTEMS.ORG
├── Domain Controllers
│   └── DC-1 (Windows Server 2022; Active Directory / GPO administration)
├── NEXUM - Workstations   [PILOT OU]
│   └── CLIENT-01 (Windows 11; applied security baseline)
└── Other existing OUs and systems (not targeted by this exercise)

FILE01 (Windows Server 2022): existing file server, not targeted by this GPO
```

## Implementation record

1. Located the existing `CLIENT-01` computer object in the default `CN=Computers` container.
2. Created a new, empty root-level OU: `NEXUM - Workstations`.
3. Reviewed its Group Policy Inheritance view; **Default Domain Policy** appeared as the inherited policy.
4. Moved only `CLIENT-01` into the new OU. Confirmed the new distinguished name.
5. Created `NEXUM - Workstation Security Baseline - LAB` as an initially unlinked GPO.
6. Configured **Interactive logon: Machine inactivity limit** to **900 seconds** in the computer security policy.
7. Linked the GPO to the pilot OU; confirmed the link was enabled.
8. On `CLIENT-01`, refreshed computer policy using an elevated command prompt:

   ```cmd
   gpupdate /target:computer /force
   ```

9. On `CLIENT-01`, verified the computer identity and applied GPOs:

   ```cmd
   hostname
   gpresult /scope computer /r
   ```

10. Queried the endpoint's configured timeout:

    ```cmd
    reg query "HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System" /v InactivityTimeoutSecs
    ```

11. Conducted an inactivity test. The user left `CLIENT-01` idle while interacting with the **host** computer. The VM display went dark; upon returning to the VM, Windows presented a password-required sign-in screen for `NEXUMSYSTEMS\itlab01`.

## Validation results

| Check | Evidence / result | Status |
| --- | --- | --- |
| Correct computer | `hostname` returned `CLIENT-01` | **Pass** |
| Correct AD scope | `CN=CLIENT-01,OU=NEXUM - Workstations,DC=NEXUMSYSTEMS,DC=ORG` visible in RSoP output | **Pass** |
| GPO processed | `gpresult /scope computer /r` lists `NEXUM - Workstation Security Baseline - LAB` and `Default Domain Policy` | **Pass** |
| Effective configuration | `InactivityTimeoutSecs` reported as `REG_DWORD 0x384` (900) | **Pass** (user-confirmed; registry screenshot kept locally, not included in this package) |
| Authentication after inactivity | Password prompt observed on return to idle VM | **Pass: observed** |
| Exact elapsed lock time | Start/end timestamps or independent timer not captured | **Not measured** |
| Exclusive cause of lock | Policy and registry support expected behavior; no independent isolation of every other lock mechanism | **Not separately tested** |
| Rollback | Procedure prepared below | **Not executed** |

**Interpretation:** The GPO appeared in the computer's applied policy list; the corresponding machine inactivity value was set to 900 seconds; and the test session subsequently required authentication after inactivity. This is stronger evidence than a configured GPO alone, but it is not evidence of an independently measured 15:00 lock interval.

## Evidence gallery

### 1. Pilot workstation OU

![Root-level NEXUM - Workstations pilot OU in Active Directory Users and Computers](evidence/01-workstation-ou.webp)

### 2. Inactivity setting configured to 900 seconds

![Group Policy Management Editor showing machine inactivity limit of 900 seconds](evidence/02-security-policy-900-seconds.webp)

### 3. Applied GPO on CLIENT-01

![CLIENT-01 hostname and gpresult listing the NEXUM workstation baseline GPO](evidence/03-gpresult-applied-gpo.webp)

### 4. Post-inactivity authentication prompt

![CLIENT-01 requesting a password after the idle test](evidence/04-windows-lock-screen.webp)

**Evidence handling:** The images above are original user-provided screenshots. A registry screenshot was reported captured locally, but was **not** supplied for inclusion in this version. None of the images independently measures elapsed inactivity time. Review screenshots for sensitive data before publishing.

## Rollback and change control (documented; NOT executed)

**Rollback goal:** Stop enforcing the 900-second auto-lock on the pilot endpoint without affecting domain controllers or unrelated OUs. **A GPO unlink by itself is not proof that a security setting disappears**, because security policy values may persist locally after their GPO is no longer defined. See Microsoft documentation under References.

**Preparation**

1. Confirm change authorization and the affected scope (`NEXUM - Workstations` only).
2. In Group Policy Management on `DC-1`, back up the custom GPO and record its current value (**900 seconds**). Capture the current `gpresult` and registry query results.
3. Confirm that no other GPO defines the same inactivity setting for the workstation.

**Controlled functional rollback on this pilot**

1. On `DC-1`, edit `NEXUM - Workstation Security Baseline - LAB` and change **Interactive logon: Machine inactivity limit** from **900** to **0** seconds. Microsoft documents 0 as disabling this particular inactivity-limit policy. Keep the GPO link temporarily enabled so the explicit change is delivered.
2. On `CLIENT-01`, run an elevated command prompt:

   ```cmd
   gpupdate /target:computer /force
   ```

3. Restart **CLIENT-01 only** so the change can take effect.
4. Verify the effective value using the same `reg query` command. Expect `0x0` if the explicit setting of 0 took effect. Confirm the GPO processing results and conduct an appropriate functional check, accounting for any *other* screen saver or locking policies.
5. Only after confirming that the intended baseline is no longer enforced, optionally **disable the GPO link** at `NEXUM - Workstations`. Run `gpupdate` and verify again. **Do not delete the GPO** or alter `Default Domain Policy` as part of this test.

**Caution on exact restoration:** A functional rollback to **0** is not necessarily identical to the workstation's pre-project state, which was not recorded. Changing a security setting to **Not Defined** or unlinking its GPO may leave an earlier local value in place. For an exact original-state restoration, first establish the previous baseline and identify any other policy owners; only then determine whether cleanup of a residual local value is required. Avoid direct registry edits without a verified baseline and an approved recovery plan.

**Rollback status:** **Plan only; not tested or performed.** The working 900-second GPO remains the lab's intended configuration at the time this report was prepared.

## Lessons learned

- **GPO creation is not deployment.** Linking to the correct OU and checking effective client-side application are distinct steps.
- **Correct scope prevents collateral changes.** The pilot OU allowed focused testing without linking the baseline to the entire domain or Domain Controllers OU.
- **Verify the machine before troubleshooting.** Running `gpresult` on `DC-1` initially showed only domain-controller policies; running it on `CLIENT-01` showed the intended workstation baseline.
- **Validate at multiple layers.** GPMC setting → `gpupdate` → `gpresult` → registry query → actual user-facing lock behavior.
- **Black screen alone is insufficient.** The password-required screen after returning to the VM was the meaningful authentication observation.
- **A rollback must be verifiable.** Removing a GPO link can leave security settings behind; plan an explicit reversal and recheck the endpoint.
- **Be precise in public claims.** The lab demonstrated an observed post-inactivity lock, not a precisely timed 15-minute interval or a production rollout.

## What I would improve next time

- Record start/end timestamps or film a timer during a repeat inactivity test.
- Capture a clean registry verification screenshot and include it in the evidence folder.
- Export an HTML RSoP report using `gpresult /h` (with appropriate administrator privileges).
- Add a dedicated `CLIENT-02` to demonstrate consistency across multiple workstations, without claiming the behavior is currently fleet-wide.
- Carry out an approved rollback-and-redeploy drill in a snapshot-protected test environment, recording actual results separately.

## Interview explanation

> In my Windows Server 2022/Windows 11 home lab, I created a dedicated workstation OU, deployed a 900-second inactivity-lock security setting through a custom Group Policy Object, and validated application on a domain-joined client. I used `gpresult` and a registry query to check effective configuration, then observed that the session required reauthentication after inactivity. I documented the rollback, including the risk of persistent security settings after unlinking a GPO.

## Resume-ready project bullet

- **Configured and validated** a Windows 11 workstation security baseline in a simulated Windows Server 2022/Active Directory environment, using OU-scoped Group Policy, `gpresult`, registry verification, and endpoint behavior testing; documented an explicit rollback procedure.

## References

- [Microsoft Learn — Interactive logon: Machine inactivity limit](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/interactive-logon-machine-inactivity-limit)
- [Microsoft Learn — Administer security policy settings (including persistence after unlinking)](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/security-policy-settings/administer-security-policy-settings)
- [Microsoft Learn — Troubleshoot unexpected RDS session locks or disconnections (policy/registry mapping)](https://learn.microsoft.com/en-us/troubleshoot/windows-server/remote/troubleshoot-unexpected-rds-session-locks-or-disconnections)
- [Microsoft Learn — Group Policy Management Console](https://learn.microsoft.com/en-us/windows-server/identity/ad-ds/manage/group-policy/group-policy-management-console)

---

**Portfolio integrity statement:** All work described above was performed in a personally managed simulated enterprise/home lab. No claims are made about administering a live employer's production environment.
