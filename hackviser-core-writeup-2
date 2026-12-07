# Incident Response — Notes

In an organization, it is important to have a clear, well-thought-out, and regularly
updated policy highlighting the steps to take when an incident occurs. Now, there are
events and there are incidents.

An event is a change of state, or an observable change, in a system, while an incident
is an event that poses a security risk. So every incident is an event, but not every
event is an incident.

## What is incident response?

Incident response is the act of detecting, analysing, containing, and managing the
consequences of a cybersecurity attack, to minimize the damage and shorten the
response time.

It is important to plan this out beforehand because it helps avoid chaos and panic, it
ensures there is a clear plan to catch all IoCs before the attacker cleans them out,
and it supports continuous improvement within the organization.

Two popular frameworks developed for incident response are **NIST SP 800-61** and the
**SANS** framework. NIST SP 800-61 Rev.2 is widely used, though Rev.3 (April 2025) added
the **Govern** function, bringing business management and information security closer
together.

The SANS framework is similar to NIST but is outlined as **PICERL**:

- **Preparation:** Two components here. First, the *people* aspect (who is in charge of
  the data, who is the CISO, is there a legal team on ground too?), then the *technology*
  aspect (has Sysmon been activated, is there a SIEM, what is the system baseline for
  detecting anomalous behaviour?). Care should also be taken to identify the organization's
  crown jewels, so you know what to guard. There should also be an Incident Response
  toolkit, as the CSIRT cannot tackle an incident on a compromised system — so a safe
  environment is needed, both online and physical.

- **Identification:** Two ways this is done — manually (a CSIRT digging through logs or
  watching the dashboard and observing the system's behaviour) or automatically (through
  tools and SIEMs). One has to be aware of the techniques an attacker uses to deliver a
  payload, e.g. entering a command directly into PowerShell in Base64 to slow down anyone
  monitoring the logs from quickly deciphering the attack. And always remember to manually
  turn on the logging function for PowerShell. The team has to be skilled at different
  types of analysis, such as log analysis, network analysis, and disk/memory analysis.
  There will always be IoCs left behind to follow.

- **Containment:** The CSIRT contains the environment to prevent the attacker from
  infecting other systems. This could be done by cutting off the affected system from the
  network, blocking the attacker's IP at the firewall to disrupt their C2, introducing a
  virtual patch to block the attack, updating the WAF to block the attacker's specific
  payload, and isolating the affected subnet. ALWAYS assume all passwords and tokens have
  been compromised. It is not enough to just disconnect the attacker — most have already
  planted backdoors for re-entry, so you need to strengthen the system overall to prevent
  re-entry during cleanup.

- **Eradication:** All traces of the attacker are flushed out. Suspicious processes are
  killed. The vulnerability the attacker exploited is patched. The data gathered from the
  attack is fed into the SIEM to help prevent their return. Remove any suspicious .exe
  files running from unusual folders, and check that no new processes have been added to
  boot automatically.

- **Recovery:** The affected system is slowly brought back into normal operation, under
  strict monitoring and in stages. Log-on attempts on that system should be closely
  watched, and the threshold for failed log-on alerts lowered.

- **Lessons Learned:** The team comes together, gathers all information regarding the
  incident, uses that knowledge to strengthen the system as a whole, and prepares a
  report for stakeholders and other interested parties.

It is worth noting that there are various playbooks available online to study, so you
avoid starting from scratch when analysing an attack. And it is very important to
document any attack and report it to the necessary parties, to avoid stiff fines and
reputational damage.
